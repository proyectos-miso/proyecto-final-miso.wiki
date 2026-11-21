**Equipo 7** · Oscar Rafael Saraza Briceño, David Gutiérrez, Juan Camilo Peña Perdomo  
**Repositorio:** https://github.com/proyectos-miso/proyecto-final-miso  
**Versión del documento:** cierre del Sprint 3 (noviembre de 2026)

---

## 1. Propósito y alcance

Solventa es una aseguradora digital de seguros de vida asociados a créditos hipotecarios. El producto tiene tres canales:

- **Portal web** para el personal de Solventa y de los socios: el asesor cotiza, suscribe, emite y cobra; el analista consulta pólizas, opera endosos y dictamina siniestros.
- **App Android** para el asegurado: consulta sus pólizas aun sin conexión, reporta siniestros con evidencia fotográfica y sigue su estado.
- **API B2B** para los socios de distribución (bancos), que cotizan y emiten la póliza dentro de su propio canal.

Este documento describe la arquitectura, los componentes, la seguridad, la infraestructura, el proceso de integración y despliegue, las pruebas y cómo ejecutar el sistema. Las decisiones de diseño están registradas en los ADR de [`docs/adr/`](https://github.com/proyectos-miso/proyecto-final-miso/tree/dev/docs/adr) (sección 13).

## 2. Visión general

| Actor | Canal | Qué hace |
|---|---|---|
| Asesor comercial | Portal web | Identifica al cliente, registra su consentimiento, cotiza, emite con firma OTP y cobra la primera prima |
| Analista de operaciones (Solventa) | Portal web | Busca pólizas, descarga carátulas, registra endosos, renovaciones y cancelaciones, dictamina siniestros, administra socios, audita decisiones y genera reportes regulatorios |
| Analista de un socio | Portal web | Lo mismo que el analista de Solventa, limitado a las pólizas y siniestros de su socio |
| Asegurado | App Android | Ingresa con contraseña y código SMS o con huella, consulta sus pólizas sin conexión, reporta siniestros y consulta su estado |
| Socio de distribución | API B2B | Obtiene un token OAuth2, cotiza y emite pólizas desde su canal, sujeto a una cuota |
| Oráculo de eventos | API | Envía eventos firmados que abren siniestros paramétricos |

```mermaid
flowchart LR
    asesor([Asesor / Analista]) -->|HTTPS| portal[Portal web Angular]
    asegurado([Asegurado]) --> app[App Android]
    socio([Socio B2B]) -->|OAuth2| api
    oraculo([Oráculo]) -->|HMAC| api
    portal -->|/api/v1| api[Backend FastAPI]
    app -->|/api/v1| api
    api --> db[(PostgreSQL 16)]
    api --> s3[(S3 documentos)]
    api --> sqs[[SQS eventos]]
    api --> fcm[Firebase Cloud Messaging]
    api --> sms[SMS: consola o Twilio]
```

Las cuatro aplicaciones (backend, portal, app e infraestructura) son independientes y solo se comunican por la API REST (ADR 0001 y 0002).

## 3. Arquitectura del backend

### 3.1 Tecnología

Python 3.12, FastAPI, SQLAlchemy asíncrono con asyncpg, PostgreSQL 16, Alembic, boto3 (S3 y SQS), fpdf2 (PDF), PyJWT, bcrypt y firebase-admin. Dependencias con Poetry.

### 3.2 Estilo: hexagonal por módulo, con un BFF por canal

- Cada **módulo** de negocio concentra su dominio, sus servicios y sus tablas (ADR 0003 y 0004). El módulo `identity` ya separa puertos y adaptadores; en los demás esa separación está registrada como pendiente en el ADR 0004.
- Cada **canal** tiene su propio router BFF, que actúa como adaptador de entrada y aplica los roles del canal (ADR 0005).
- `core/` reúne la infraestructura compartida: configuración, base de datos, seguridad, idempotencia, triggers de inmutabilidad, outbox, SMS, almacenamiento y migraciones.
- `main.py` es la raíz de composición: middlewares, routers, migraciones al arrancar, semillas y tareas en segundo plano.

| Módulo | Responsabilidad |
|---|---|
| `auth` | Usuarios del portal (asesor y analistas), 2FA TOTP y sesiones |
| `identity` | Cuentas de asegurados: contraseña, OTP por SMS, credencial biométrica del dispositivo, bloqueos y recuperación |
| `profile` | Consentimiento de tratamiento de datos, asegurabilidad (18 a 75 años) y catálogos |
| `rating` | Motor de tarifa, degradación por buró lento, socios B2B y su cuota |
| `underwriting` | Reglas de suscripción, rechazos inmutables, auditoría y recálculo de decisiones |
| `policy` | Emisión, búsqueda, detalle enmascarado, carátula PDF, endosos, cancelación, renovación y vencimiento |
| `payments` | Cobro idempotente de la prima y pagos a beneficiarios (pasarela simulada) |
| `claims` | Reporte desde la app, bandeja y dictamen del analista, documentos, peritos y siniestros paramétricos |
| `notifications` | Notificaciones push por FCM y preferencias del asegurado |
| `assistance` | Prestadores cercanos y solicitudes de asistencia |
| `reports` | Reporte mensual CSV/PDF al regulador y al reasegurador, e indicadores de operación |

### 3.3 API

Prefijo `/api/v1`. La especificación OpenAPI la genera FastAPI y se consulta en `/docs` y `/redoc` fuera de producción.

| Canal (BFF) | Prefijo | Quién lo usa | Operaciones principales |
|---|---|---|---|
| Acceso del asegurado | `/auth` | App | OTP, login, refresh, logout, registro y revocación de dispositivo, login biométrico, recuperación de contraseña |
| Asegurado | `/insured` | App | Pólizas, carátula, renovación, siniestros (reporte con hasta 5 fotos y documentos), preferencias y token push, prestadores, asistencia |
| Portal del asesor | `/experience` | Portal (rol `advisor`) | Login TOTP, validación del cliente, consentimiento con OTP, cotización, OTP de firma, emisión, cobro |
| Portal del analista | `/experience` | Portal (rol `analyst`) | Búsqueda y detalle de pólizas, carátula, endosos, cancelación, renovación, auditoría, siniestros (asignar, dictaminar, reintentar pagos), socios, indicadores, recálculo de decisiones, reportes |
| Socios | `/quote-edge` | Socios B2B | Token OAuth2, cotización, emisión y consultas |
| Oráculo | `/oracle` | Proveedor externo | Eventos firmados que abren siniestros paramétricos |

`GET /health` responde la salud del servicio y lo usa el balanceador.

Convenciones (ADR 0002 y 0007): JSON en snake_case, errores con mensaje fijo en español en `detail`, `Idempotency-Key` en las operaciones que cobran o crean recursos, `429` con `Retry-After` al superar una cuota.

### 3.4 Modelo de datos

PostgreSQL 16. El esquema se versiona con Alembic (migraciones `0001` a `0009`) y se aplica al arrancar el backend (ADR 0025).

| Módulo | Tablas |
|---|---|
| core | `idempotency_records`, `outbox`, `processed_messages` |
| auth | `users` |
| identity | `insured_accounts`, `identity_verifications`, `insured_otps`, `document_otps`, `insured_devices`, `login_locks`, `revoked_tokens`, `login_attempts` |
| profile | `consents`, `financial_entities`, `cities` |
| rating | `partners`, `quotes` |
| underwriting | `underwriting_rejections` |
| policy | `policies`, `policy_events`, `policy_signatures` |
| payments | `payment_transactions`, `payouts` |
| claims | `claims`, `claim_photos`, `claim_documents`, `claim_events`, `experts`, `oracle_events` |
| notifications | `push_tokens`, `push_preferences` |
| assistance | `providers`, `assistance_requests` |

Las tablas `quotes`, `underwriting_rejections`, `policy_events`, `policy_signatures` y `claim_events` son **inmutables**: un trigger de PostgreSQL rechaza cualquier UPDATE o DELETE.

Los usuarios del portal (`users`) y los asegurados (`insured_accounts`) están en módulos distintos porque tienen mecanismos de acceso, reglas de bloqueo y ciclos de vida diferentes. Una cuenta de asegurado nunca puede tener un rol del portal.

### 3.5 Procesos asíncronos e integraciones

- **Outbox transaccional** (ADR 0026 y 0030): cada evento de negocio se guarda en la misma transacción que el cambio. Un publicador lo envía a SQS cada 5 segundos y un consumidor lo procesa una sola vez, deduplicando con `processed_messages`. Tras 8 intentos fallidos el mensaje va a la cola de errores (DLQ).
- **Eventos:** PolicyIssued, PaymentApproved, ClaimFiled, ClaimStatusChanged, RenewalDue, ClaimDocumentsAdded y AssistanceRequested. Los cambios de siniestro y los avisos de renovación generan notificaciones push.
- **S3:** carátulas de pólizas, fotos y documentos de siniestros, e imágenes de verificación de identidad, con enlaces prefirmados de corta vigencia (ADR 0023).
- **Buró de crédito:** consulta con tiempo máximo de 400 ms; si no responde, la cotización sale con perfil parcial y puntaje neutro.
- **Servicios simulados:** pasarela de pagos y verificador de identidad, detrás de puertos para cambiarlos por proveedores reales (ADR 0031).
- **Tareas diarias:** vencimiento de pólizas, avisos de renovación y purga de claves de idempotencia.

## 4. Portal web

- **Tecnología:** Angular 22 con componentes standalone, sin zone.js, carga diferida por pantalla y estado con Signals (ADR 0008 a 0012). Sin librerías de componentes: estilos con design tokens propios.
- **Estructura:** `core/` (sesión, interceptor HTTP, guards, servicios de API) y `features/` (un contenedor por flujo: auth, cotizador, gestión, siniestros, socios, auditoría, operación).
- **Acceso por rol:**

| Ruta | Pantalla | Quién entra |
|---|---|---|
| `/login` | Ingreso con contraseña y TOTP | Todos |
| `/cotizador` | Cotizador en 5 pasos | Asesor |
| `/gestion` | Consulta y operación de pólizas | Analistas |
| `/siniestros` | Bandeja y expediente de siniestros | Analistas |
| `/socios`, `/auditoria`, `/operacion` | Administración de socios, auditoría, indicadores | Solo analistas de Solventa |

- **Sesión:** el token de acceso se guarda en `sessionStorage`. Un único interceptor agrega el token y, ante un 401, lo renueva una vez antes de cerrar la sesión.
- **Accesibilidad:** objetivo WCAG 2.2 AA (roles de alerta y estado, `aria-live`, foco gestionado en paneles, tablas con encabezados).
- **Despliegue:** compilación estática servida desde S3 a través de CloudFront, en el mismo dominio que la API.

## 5. App Android

- **Tecnología:** Kotlin 2.1 y Jetpack Compose. minSdk 33, targetSdk 35.
- **Arquitectura:** MVVM con capas `ui`, `domain` y `data` (ADR 0013), inyección de dependencias manual en `SolventaApplication` (ADR 0014) y navegación por estado en una sola actividad (ADR 0015). La red usa `HttpURLConnection` detrás de interfaces de dominio (ADR 0016).
- **Almacenamiento seguro:**
  - Credencial del dispositivo cifrada con una llave del Android Keystore que exige huella (ADR 0017). Los tokens solo viven en memoria.
  - Copia local de pólizas y reportes en Room con SQLCipher, una base por cuenta (ADR 0021).
  - Fotos de siniestros cifradas con AES-256-GCM, fuera de la galería (ADR 0024).
  - `allowBackup=false` y bloqueo de capturas de pantalla en el reporte de siniestros.
- **Trabajo en segundo plano:** WorkManager sincroniza las pólizas al recuperar la conexión y envía los reportes de siniestro en cola (ADR 0022).
- **Cámara y ubicación:** CameraX con ubicación precisa y hora validada por un reloj confiable. Escaneo de documentos con ML Kit (ADR 0032).
- **Dirección de la API:** se define al compilar con `-PapiBaseUrl=…`. La versión release exige HTTPS.

## 6. Seguridad

### 6.1 Autenticación por actor

| Actor | Mecanismo |
|---|---|
| Asesor y analistas | Contraseña (bcrypt) y código TOTP de 6 dígitos, sin reutilizar pasos. Bloqueo tras 5 fallos durante 15 minutos. JWT de acceso de 15 minutos y refresh de 7 días, rotado y revocado al cerrar sesión |
| Asegurado | Contraseña y OTP por SMS (guardado como HMAC, vence en 5 minutos, 3 intentos). Bloqueo creciente de 15, 30 y 60 minutos tras 5 fallos. Límites por cuenta y por IP. Después, credencial biométrica del dispositivo. Recuperación de contraseña con OTP que invalida todas las sesiones |
| Socio B2B | OAuth2 client credentials con secreto guardado como hash. Token de 60 minutos. Un socio revocado recibe 401 |
| Oráculo | Firma HMAC-SHA256 del cuerpo con ventana de 5 minutos |

### 6.2 Autorización y aislamiento

- Cada ruta exige un rol (`advisor`, `analyst`, `insured`, `partner`).
- El analista de un socio solo ve recursos de su socio; un recurso ajeno responde como si no existiera (404).
- El asegurado solo ve sus pólizas y siniestros, identificados por el documento del token.

### 6.3 Protección de datos

- **En tránsito:** HTTPS en CloudFront. El balanceador es interno y solo CloudFront llega a él por la red privada de AWS (ADR 0020).
- **En reposo:** RDS, S3 y SQS cifrados con llaves KMS. Secretos del backend en AWS Secrets Manager (ADR 0029).
- **Minimización:** documento, correo y teléfono se muestran enmascarados en búsquedas, detalles, carátulas y expedientes. Los eventos del outbox solo transportan identificadores. La ubicación del asegurado en una solicitud de asistencia no se guarda.
- **Integridad y auditoría:** registros inmutables, hash SHA-256 del consentimiento, huella SHA-256 de cada foto y documento, registro de intentos de ingreso y recálculo de decisiones de suscripción.
- **Encabezados de seguridad en CloudFront:** HSTS, Content Security Policy estricta, `X-Frame-Options: DENY`, `nosniff` y Referrer-Policy.

### 6.4 Resiliencia y abuso

- **Cuota por socio:** encabezados `X-RateLimit-*` y respuesta 429 con `Retry-After` al superarla.
- **Idempotencia:** la misma clave con el mismo cuerpo devuelve la respuesta original; con otro cuerpo, 409. Aplica a cotizaciones B2B, cobros, emisión y asistencia.
- **Límites de tamaño:** 413 para cuerpos que superan el máximo (fotos JPEG de hasta 2 MB).

## 7. Infraestructura en AWS

Terraform con un root y un módulo por componente (ADR 0018). Región `us-east-1`. Estado remoto en S3 con bloqueo en DynamoDB, uno por ambiente (ADR 0019).

```mermaid
flowchart LR
    u([Usuario]) -->|HTTPS| cf[CloudFront + encabezados de seguridad]
    cf -->|resto de rutas| s3w[(S3 portal web)]
    cf -->|/api/* y /health por VPC origin| alb[ALB interno]
    subgraph VPC 10.0.0.0/16 · 2 zonas
        alb --> ecs[ECS Fargate · 2 a 6 tareas]
        ecs --> rds[(RDS PostgreSQL 16 Multi-AZ)]
        ecs --> nat[NAT Gateway]
    end
    ecs --> s3d[(S3 documentos · KMS)]
    ecs --> sqs[[SQS eventos + DLQ]]
    ecs --> sm[Secrets Manager]
```

| Módulo | Recursos |
|---|---|
| `vpc` | VPC con 2 subredes públicas y 2 privadas en dos zonas, Internet Gateway y NAT Gateway |
| `alb` | Balanceador interno que solo acepta tráfico de CloudFront; alarmas de errores 5XX y de tareas no saludables |
| `ecr` | Repositorio de imágenes del backend con escaneo al subir |
| `ecs` | Clúster Fargate, tareas de 0,5 vCPU y 1 GB, autoescalado de 2 a 6 tareas al 70 % de CPU, secretos inyectados desde Secrets Manager |
| `rds` | PostgreSQL 16 `db.t4g.micro` Multi-AZ, cifrado con KMS, backups de 7 días y protección contra borrado |
| `storage_events` | Bucket de documentos versionado y cifrado; cola SQS con su DLQ |
| `web_hosting` | Bucket privado del portal, CloudFront con VPC origin, política de encabezados de seguridad y función de rutas del portal |

**Recorrido de una petición:** el usuario llega a CloudFront por HTTPS. Las rutas `/api/*` y `/health` siguen por el VPC origin al balanceador interno, de ahí a una tarea de ECS y a RDS. Las demás rutas sirven el portal desde S3. La app móvil usa la misma dirección de CloudFront con `/api/v1/`.

Las pruebas de Terraform (`terraform/tests/`) calculan el plan completo con un proveedor de AWS simulado, para detectar errores antes de desplegar.

## 8. Integración y despliegue continuos

El proceso completo está en [`docs/ci-cd.md`](https://github.com/proyectos-miso/proyecto-final-miso/blob/dev/docs/ci-cd.md) y en la página [Pipeline CI/CD](https://github.com/proyectos-miso/proyecto-final-miso/wiki/Pipeline-CI-CD) de la wiki.

**Integración continua** (`.github/workflows/ci.yml`), en cada push y pull request:

| Job | Qué verifica |
|---|---|
| Backend CI | pytest contra PostgreSQL 16 y S3 emulado, cobertura mínima del 85 % |
| Web CI | Pruebas Vitest con cobertura y compilación de producción |
| Mobile CI | Pruebas unitarias, de pantallas (Robolectric y Compose) y del cliente HTTP, con cobertura Kover |
| Mobile release | Al integrar a `dev`, APK de release firmado como artefacto |
| Terraform CI | Formato, validación y prueba del plan |
| SonarCloud | Quality gate «Sonar way» sobre el código nuevo |
| SDD gate | Paquetes de especificación, secretos, rutas críticas y dependencias |

Cada job publica un resumen de pruebas en la ejecución y guarda los reportes JUnit.

**Despliegue continuo** (`.github/workflows/deploy.yml`), al integrar a `main`:

1. **Infraestructura:** espera la aprobación de un revisor del ambiente `produccion` y aplica Terraform.
2. **Backend:** construye la imagen, la sube a ECR y actualiza el servicio de ECS hasta que queda estable.
3. **Portal:** compila y sincroniza con S3, e invalida la caché de CloudFront.
4. **Prueba de humo:** verifica el portal, la salud del backend y que la API responde, solo con peticiones GET.

**Apagado** (`destroy.yml`): manual y con confirmación escrita, para dejar el costo en cero entre entregas.

**Ramas y versiones:** GitFlow con `feature/HU-…` y `hotfix/…` hacia `dev`, y `dev` hacia `main` por pull request. `dev` y `main` exigen PR con una aprobación y no admiten force push ni borrado. Cada cierre de sprint se etiqueta en `main` y se publica como release (`v0.2.0`, `v0.3.0`).

**Desarrollo guiado por especificaciones (SDD):** cada historia tiene un paquete en `specs/<historia>/` con requisitos, diseño, evaluación de seguridad, casos de prueba y gate. Los git hooks y el CI bloquean cambios en rutas críticas sin su paquete, secretos en el código y commits que no nombran la historia.

## 9. Pruebas y calidad

| Componente | Herramientas | Pruebas aprobadas en el CI |
|---|---|---|
| Backend | pytest con PostgreSQL real y S3/SQS emulados; pruebas de contratos de arquitectura | 793 unitarias y de integración |
| Portal web | Vitest con jsdom | 222 en 34 archivos |
| App Android | JUnit, MockK, Robolectric, Compose UI test, MockWebServer, WorkManager testing | 644 unitarias, más 29 instrumentadas que corren en dispositivo |
| Infraestructura | `terraform test` con proveedor simulado | 4 pruebas de plan |

Cifras de la ejecución del 20 de noviembre de 2026 en `dev`, sin fallos: https://github.com/proyectos-miso/proyecto-final-miso/actions/runs/44810693834

Cobertura medida con pytest-cov, Vitest (lcov) y Kover, consolidada en SonarCloud: https://sonarcloud.io/project/overview?id=proyectos-miso_proyecto-final-miso

Además, cada historia registra en su paquete de specs los casos de prueba funcionales, de seguridad y de accesibilidad ejecutados, con su evidencia.

## 10. Ejecución en local

**Requisitos:** Docker, Python 3.12 con Poetry, Node 22, JDK 17 y Android SDK (o `mise`, que fija las versiones).

```bash
# Base de datos y emulador de S3/SQS (Floci)
docker compose up -d postgres floci

# Backend: crear backend/.env desde .env.example y generar JWT_SECRET_KEY y OTP_SECRET_KEY
cd backend && poetry install
poetry run uvicorn app.main:app --reload --port 8000
# http://localhost:8000/health · http://localhost:8000/docs

# Portal web (proxy hacia el backend local)
cd web && npm install && npm start
# http://localhost:4200

# App Android (emulador: la API local es http://10.0.2.2:8000/api/v1/)
cd movil && ./gradlew assembleDebug
adb install app/build/outputs/apk/debug/app-debug.apk
```

Fuera de producción el backend siembra cuentas de prueba para cada perfil; están documentadas en el README del repositorio.

**Pruebas:**

```bash
cd backend && poetry run pytest
cd web && npm test -- --watch=false && npm run build
cd movil && ./gradlew testDebugUnitTest
cd terraform && terraform fmt -check && terraform validate && terraform test
python sdd/tools/sdd.py gate --base origin/dev
```

## 11. Configuración

Variables de entorno del backend (`backend/app/core/config.py`). Los valores de los secretos nunca se guardan en el repositorio: en producción vienen de Secrets Manager.

| Grupo | Variables |
|---|---|
| General | `ENVIRONMENT`, `API_V1_STR`, `CORS_ORIGINS` |
| Base de datos | `DATABASE_URL` o `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` |
| Tokens y sesión | `JWT_SECRET_KEY`, `OTP_SECRET_KEY` (obligatorias, mínimo 32 caracteres y distintas), `ACCESS_TOKEN_EXPIRE_MINUTES`, `REFRESH_TOKEN_EXPIRE_DAYS`, `PARTNER_TOKEN_EXPIRE_MINUTES`, `MAX_FAILED_LOGIN_ATTEMPTS`, `LOCKOUT_DURATION_MINUTES` |
| SMS | `SMS_PROVIDER` (`console` o `twilio`), `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_FROM_NUMBER` |
| AWS | `AWS_REGION`, `AWS_ENDPOINT_URL`, `S3_DOCUMENTS_BUCKET`, `SQS_EVENTS_URL` |
| Otros | `BUREAU_TIMEOUT_SECONDS`, `FIREBASE_CREDENTIALS_JSON`, `ORACLE_SECRET`, `REGISTRATION_ENABLED` |

Con `ENVIRONMENT=production` se apagan la documentación interactiva, los códigos de prueba en las respuestas y las cuentas sembradas.

## 12. Limitaciones conocidas

- La separación en puertos y adaptadores solo está completa en el módulo `identity`; los demás módulos siguen el plan de migración del ADR 0004.
- La pasarela de pagos, el verificador de identidad y el buró de crédito son simulados.
- Sin dominio propio: el portal y la API usan el dominio de CloudFront, que cambia cada vez que se recrea la infraestructura.
- Un solo NAT Gateway para las dos zonas, por costo.

## 13. Decisiones de arquitectura (ADR)

| ADR | Decisión |
|---|---|
| 0001 | Aplicaciones separadas (backend, web, móvil, infraestructura) que solo se comunican por la API |
| 0002 | API REST/JSON en `/api/v<N>/<canal>/`, con OpenAPI como fuente de verdad |
| 0003 | Arquitectura hexagonal por módulo en el backend |
| 0004 | Estructura fija de archivos por módulo |
| 0005 | Un router BFF por canal como adaptador de entrada |
| 0006 | SQLAlchemy asíncrono detrás de repositorios y unidad de trabajo |
| 0007 | Errores de dominio con mensaje fijo en español, mapeados a HTTP en el router |
| 0008 | Angular standalone, Signals y sin zone.js |
| 0009 | Portal organizado por features, un contenedor por flujo |
| 0010 | HTTP solo en servicios de `core` con un interceptor |
| 0011 | Formularios template-driven ligados a Signals |
| 0012 | Design tokens propios, sin librería de componentes |
| 0013 | App MVVM con capas domain, data y ui |
| 0014 | Inyección de dependencias manual |
| 0015 | Navegación por estado en una sola actividad |
| 0016 | Cliente HTTP detrás de interfaces de dominio |
| 0017 | Keystore y biometría; tokens solo en memoria |
| 0018 | Un root de Terraform con un módulo por componente de AWS |
| 0019 | Ambientes y estado de Terraform en S3 |
| 0020 | Balanceador interno detrás de CloudFront con VPC origin |
| 0021 | Base local por cuenta cifrada con Room y SQLCipher |
| 0022 | Trabajo en segundo plano con WorkManager |
| 0023 | Documentos en S3 con enlaces prefirmados |
| 0024 | Evidencia de siniestros cifrada en el dispositivo |
| 0025 | Esquema versionado con Alembic, aplicado al arrancar |
| 0026 | Outbox publicado a SQS con entrega al menos una vez |
| 0027 | Siniestros paramétricos desde eventos firmados del oráculo |
| 0028 | Token de solo reporte dentro de la familia de sesión |
| 0029 | Secretos del backend en Secrets Manager |
| 0030 | Consumidor del outbox con efecto de una sola vez |
| 0031 | Verificación de identidad detrás de un puerto |
| 0032 | Escaneo de documentos detrás de un puerto (ML Kit con respaldo de cámara) |
