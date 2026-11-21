**Equipo 7** · Oscar Rafael Saraza Briceño, David Gutiérrez, Juan Camilo Peña Perdomo  
**Versión:** cierre del Sprint 3 (noviembre de 2026)

---

## 1. Introducción

Solventa es una aseguradora digital de seguros de vida para créditos hipotecarios. Este instructivo explica cómo usar el producto según su perfil:

| Perfil | Dónde trabaja | Sección |
|---|---|---|
| Asesor comercial | Portal web | [3. Asesor: cotizar y emitir](#3-asesor-cotizar-y-emitir-una-póliza) |
| Analista de operaciones | Portal web | [4. Analista: pólizas y siniestros](#4-analista-pólizas-y-siniestros) |
| Analista de Solventa | Portal web | [5. Funciones exclusivas de Solventa](#5-funciones-exclusivas-de-solventa) |
| Asegurado | App Android | [6. App del asegurado](#6-app-del-asegurado) |
| Socio de distribución | API B2B | [7. Socios: integración por API](#7-socios-integración-por-api) |

**Requisitos:**
- **Portal web:** un navegador actualizado (Chrome, Edge, Firefox o Safari) y la dirección del portal que entrega el equipo de Solventa.
- **App:** un teléfono Android 13 o superior, con huella registrada para usar el ingreso biométrico.

## 2. Ingreso al portal web

Todos los perfiles del portal entran por la misma pantalla.

1. Abra la dirección del portal. Verá **«Iniciar Sesión en Solventa»**.
2. Escriba su **Usuario Corporativo** (correo) y su **Contraseña**.
3. Abra su aplicación autenticadora (Google Authenticator, Microsoft Authenticator u otra) y escriba el **Código 2FA (TOTP)** de 6 dígitos.
4. Toque **«Ingresar al Cotizador»**. El portal lo lleva a su pantalla de inicio según su perfil: el asesor al cotizador y el analista a la consulta de pólizas.

> 📷 _Captura: pantalla de ingreso del portal._

**Si algo falla:**
- **«Credenciales o código de verificación inválidos»:** revise el correo, la contraseña y que el código no haya vencido (cambia cada 30 segundos).
- **«Cuenta bloqueada por seguridad tras múltiples intentos fallidos»:** después de 5 intentos fallidos la cuenta se bloquea 15 minutos. Espere e intente de nuevo.

Para salir, toque **«Cerrar sesión»** arriba a la derecha.

## 3. Asesor: cotizar y emitir una póliza

El cotizador guía la venta en cinco pasos: **1. Identificación**, **2. Consentimiento**, **3. Cotización**, **4. Coberturas** y **5. Emisión y Pago**.

### Paso 1 · Identificación y datos del riesgo

1. En **«Datos del Titular Solicitante»** escriba el tipo y número de documento, la fecha de nacimiento, los nombres, los apellidos, el celular y el correo. El portal muestra la edad: el cliente debe tener entre 18 y 75 años.
2. En **«Datos del crédito y riesgo a asegurar»** elija la entidad financiera y la ciudad, y escriba el monto del préstamo (mínimo $10.000.000), el plazo en meses (de 36 a 360) y el nivel de riesgo ocupacional (de 1 a 5).
3. Toque **«Validar y continuar →»**. El indicador cambia a **«Elegible»** o **«No asegurable»**.

> 📷 _Captura: paso 1 con el cliente elegible._

Si faltan datos, el portal dice **«Revise estos campos: …»**, los marca y lleva el cursor al primero.

### Paso 2 · Consentimiento de tratamiento de datos

La ley exige la autorización del cliente antes de consultar su información financiera.

1. Elija la **vigencia del consentimiento** (15, 30, 60, 90 o 365 días).
2. Toque **«Solicitar código»**. El cliente recibe un código por SMS.
3. Escriba el **código OTP** que le dicte el cliente y revise la finalidad y el alcance de la autorización.
4. Marque la casilla **«El cliente autoriza de manera previa, expresa e informada…»**.
5. Toque **«Registrar consentimiento»**. El portal muestra el número del consentimiento, su vigencia y el **hash de auditoría**.

> 📷 _Captura: consentimiento registrado._

### Paso 3 · Cotización

El portal calcula la prima y muestra tres planes: **Básico**, **Estándar** y **Premium**, con el desglose **«Así se compone la prima mensual»**.

- Si un proveedor de información tarda, la cotización sale con el aviso **«Cotización calculada con perfil parcial…»**. Es válida y puede continuar.
- **Rechazo de suscripción:** si la suma pedida supera lo que se puede aprobar automáticamente, aparece **«La suscripción automática requiere revisión»** con el motivo y la **suma asegurada máxima aprobable**. Toque **«Recotizar con $X»** para ofrecerle esa suma al cliente.
- Si la cotización vence, toque **«Recotizar con datos actuales»**.

> 📷 _Captura: planes con el desglose de la prima._
> 📷 _Captura: aviso de rechazo con la suma máxima aprobable._

### Paso 4 · Coberturas, beneficiarios y firma

1. En **«Beneficiarios de la póliza»** agregue a cada beneficiario: nombre, tipo y número de documento, parentesco y porcentaje. Toque **«Agregar beneficiario»** para sumar más (hasta 10). Los porcentajes deben sumar 100 %.
2. Toque **«Enviar código de firma»**. El titular recibe un código por SMS.
3. Escriba el **código de firma** y toque **«Emitir póliza»**. El portal muestra **«Póliza emitida»** con su número, plan y vigencia.

> 📷 _Captura: póliza emitida._

### Paso 5 · Pago de la primera prima

1. Elija el **medio de pago**.
2. Toque **«Pagar $X»**. Al aprobarse verá **«Pago aprobado · recibo N»** y la póliza queda activa.

Si el pago se rechaza por fondos insuficientes, pida otro medio de pago. Si la pasarela no responde, reintente: el portal usa la misma clave de idempotencia y **nunca cobra dos veces**.

> 📷 _Captura: pago aprobado._

## 4. Analista: pólizas y siniestros

El analista de un socio solo ve las pólizas y los siniestros de su socio. El analista de Solventa ve todos.

### 4.1 Consultar pólizas

1. En **«Pólizas»**, escriba en **Buscar** un documento, un número de póliza, un socio o el nombre del titular. Puede filtrar por **Estado** (Vigente, Pendiente de pago, Cancelada, Terminada, Vencida).
2. Toque **«Buscar»**. La tabla muestra hasta 50 pólizas, las más recientes primero, con el documento enmascarado.
3. Toque el **número de una póliza** para abrir su detalle: titular (con datos enmascarados), plan y vigencia, beneficiarios, coberturas, historial de pagos y siniestros asociados.

> 📷 _Captura: búsqueda de pólizas con resultados._
> 📷 _Captura: detalle de una póliza._

Si no hay resultados, toque **«Limpiar filtro»**.

### 4.2 Descargar la carátula

En el detalle de la póliza toque **«Descargar carátula (PDF)»**. El enlace de descarga vence en 15 minutos.

### 4.3 Operar una póliza

En la sección **«Operaciones»** del detalle:

- **Endoso de beneficiarios** o **de suma asegurada:** registre el cambio con una justificación de al menos 20 caracteres y toque **«Registrar endoso»**. La suma asegurada solo se puede reducir.
- **Renovar por un año:** disponible cuando la póliza está vencida o le faltan 30 días o menos.
- **Cancelar póliza:** escriba el motivo y toque **«Confirmar cancelación»**.
- **Auditoría:** muestra la historia de la póliza.

### 4.4 Atender un siniestro

1. En **«Siniestros»** verá la bandeja **«Siniestros reportados»**. Filtre por estado (Reportado, En evaluación, Rechazado, Liquidado, Pagado). Los siniestros automáticos llevan la etiqueta **«Paramétrico»**.
2. Abra un siniestro por su radicado. El expediente muestra la póliza, quién lo reportó, las fotos con su ubicación y hora, los documentos y el historial.
3. Revise la integridad de cada foto:
   - **«Íntegra: coincide con la huella»:** la foto no cambió desde que se recibió.
   - **«Alterada…»:** la foto no coincide con su huella; no la use como prueba.
   - Avisos de **ubicación simulada** o de **hora no confirmada:** tómelos en cuenta en el dictamen.
4. En **«Atender el siniestro»**, opcionalmente asigne un perito y toque **«Tomar el caso»**.
5. Elija **«Liquidar el amparo»** (con el amparo y el valor a pagar) o **«Rechazar el amparo»**, escriba la **justificación** (mínimo 20 caracteres) y toque **«Registrar dictamen»**.

El dictamen queda en **solo lectura** y no se puede modificar. El valor a pagar no puede superar la suma asegurada del amparo. Si un pago a beneficiarios falla, toque **«Reintentar los pagos rechazados»**.

> 📷 _Captura: expediente con las fotos y su integridad._
> 📷 _Captura: dictamen registrado._

## 5. Funciones exclusivas de Solventa

Solo el analista de Solventa ve estas pestañas.

- **Reportes regulatorios:** en **«Pólizas»**, elija el mes en **«Reporte al regulador y al reasegurador»** y descargue **CSV** o **PDF**.
- **Socios:** **«Registrar socio en sandbox»** con nombre y correo de contacto. Desde la tabla puede **«Aprobar a producción»**, **«Rotar credenciales»** o **«Revocar»**. Las credenciales nuevas se muestran **una sola vez**: cópielas antes de tocar **«Ya las guardé»**.
- **Auditoría:** busque una cotización (`QUO-…`) o un rechazo (`UWR-…`) y toque **«Recalcular»** para verificar que la decisión se reproduce igual. También permite registrar la revocación del consentimiento de un cliente.
- **Operación:** indicadores, latencia frente a la meta y estado de las dependencias. Se actualiza cada 30 segundos.

## 6. App del asegurado

### 6.1 Instalación

Instale el archivo APK que entrega Solventa. Si Android lo pide, permita instalar aplicaciones de esa fuente.

### 6.2 Primer ingreso

1. Abra la app. En **«Acceso biométrico»** toque **«Ingresar con contraseña y código»**.
2. Escriba su **correo electrónico** y su **contraseña**, y toque **«Enviar código»**. Recibirá un SMS con un código que vence en 5 minutos.
3. Escriba el **código de seguridad** y toque **«Ingresar»**.
4. La app le pregunta **«¿Activar ingreso con huella?»**. Toque **«Activar»** para entrar con la huella las próximas veces.

> 📷 _Captura: acceso alternativo con el código._
> 📷 _Captura: activar el ingreso con huella._

**Si algo falla:** después de 5 contraseñas equivocadas la cuenta se bloquea por un tiempo y la app muestra cuándo puede reintentar. Si escribe mal el código 3 veces, pida uno nuevo con **«Reenviar»**.

### 6.3 Ingresar con la huella

Toque el sensor cuando la app diga **«Toque el sensor para ingresar»**. Si prefiere, toque **«Usar contraseña»**.

### 6.4 Mis pólizas

La pantalla de inicio muestra un carné por póliza, con el plan, la suma asegurada y la fecha de vigencia.

- Toque un carné para ver sus coberturas.
- **«Descargar carátula»** guarda el PDF en la carpeta Descargas.
- Si su póliza está por vencer verá **«Tu póliza vence el …»** con el botón **«Renovar»**.
- **«Última sincronización»** indica de cuándo es la información.

> 📷 _Captura: billetera de pólizas._

**Sin conexión:** si activó la huella, puede entrar y ver sus pólizas sin internet. Verá **«Sin conexión. Está viendo la copia guardada en este teléfono.»** La copia está cifrada y se actualiza sola cuando vuelve la señal.

### 6.5 Reportar un siniestro

1. Toque **«Reportar un siniestro»**.
2. **Paso 1 de 2 · Evidencia:** toque **«Tomar una foto»**. Puede tomar hasta 5. La app registra la ubicación y la hora de cada foto, y las guarda cifradas, fuera de la galería.
3. **Paso 2 de 2 · Detalle:** elija la **póliza afectada** y describa lo ocurrido (máximo 500 caracteres).
4. Toque **«Enviar reporte»**. Verá la **constancia oficial** con el **radicado oficial**.

> 📷 _Captura: evidencia con las fotos._
> 📷 _Captura: constancia con el radicado oficial._

**Permisos:** la app pide la cámara y la ubicación precisa al tomar la primera foto. Si los niega, le explica para qué los necesita y le ofrece **«Abrir ajustes»** para concederlos.

**Sin señal:** si no hay conexión, el reporte queda en **«Reporte en cola de envío»** con un **radicado provisional** (`OFF-…`). Se envía solo cuando vuelve la señal, aunque cierre la app, y entonces el radicado provisional se reemplaza por el oficial.

> 📷 _Captura: reporte en cola con el radicado provisional._

### 6.6 Consultar el estado de un siniestro

1. Abra **«Mis siniestros»**. Verá cada siniestro con su radicado, póliza, fecha y estado: Recibido, En evaluación, Aprobado, Rechazado o Pagado.
2. Toque **«Ver el historial»** para ver la línea de tiempo.
3. Si fue rechazado, verá el **motivo del rechazo** y **cómo pedir una revisión** (dentro de 30 días).
4. Puede agregar documentos con **«Agregar documentos»** (hasta 10 páginas escaneadas).

Sin conexión, la lista muestra el último estado conocido.

> 📷 _Captura: mis siniestros con su estado._

### 6.7 Avisos y asistencia

- **Avisos:** active o desactive las notificaciones de **Siniestros**, **Vencimientos** y **Pagos**.
- **Asistencia:** muestra prestadores cercanos y permite **«Pedir asistencia»**. Su ubicación solo se usa para la búsqueda y no se guarda.

### 6.8 Recuperar la contraseña

1. En el acceso alternativo toque **«¿Olvidó su contraseña?»**.
2. Escriba su correo y toque **«Enviar código»**.
3. Escriba el **código del SMS**, la **contraseña nueva** (mínimo 8 caracteres, con letras y números) y su confirmación.
4. Toque **«Cambiar contraseña»**. Por seguridad se cierran todas sus sesiones y se desactiva la huella: vuelva a activarla en el siguiente ingreso.

### 6.9 Cerrar sesión y desactivar la huella

- **«Cerrar sesión»** pide confirmación y borra del teléfono la copia de sus pólizas y reportes. La huella sigue activa para el próximo ingreso.
- **«Desactivar ingreso con huella»** quita la huella de este teléfono. La próxima vez entrará con contraseña y código.

## 7. Socios: integración por API

Los socios de distribución integran la venta del seguro en su propio canal con la API B2B. El analista de Solventa entrega las credenciales (identificador y secreto) al registrar al socio.

1. **Obtener un token:** `POST /api/v1/quote-edge/auth/token` con las credenciales del socio (OAuth2 client credentials). El token dura 60 minutos.
2. **Cotizar:** `POST /api/v1/quote-edge/quotes` con el token y una cabecera `Idempotency-Key` única por solicitud. Si reintenta con la misma clave, recibe la misma cotización sin duplicarla.
3. **Emitir:** `POST /api/v1/quote-edge/policies` con la cotización aceptada.
4. **Consultar:** `GET /api/v1/quote-edge/quotes` y `GET /api/v1/quote-edge/policies`.

**Cuota:** cada respuesta trae las cabeceras `X-RateLimit-*` con el límite, lo que queda y cuándo se renueva. Al superar la cuota, la API responde **429** con `Retry-After`: espere ese tiempo antes de reintentar.

Un socio en **sandbox** puede cotizar pero no emitir ni cobrar, hasta que Solventa lo apruebe a producción.

## 8. Mensajes frecuentes

| Mensaje | Qué significa | Qué hacer |
|---|---|---|
| «Credenciales o código de verificación inválidos» | Usuario, contraseña o código incorrectos | Revise los datos y use un código vigente |
| «Cuenta bloqueada por seguridad…» | Demasiados intentos fallidos | Espere el tiempo indicado |
| «Error de comunicación con el servidor…» | Sin conexión con el servidor | Revise su internet e intente de nuevo |
| «El solicitante tiene N años…» | El cliente está fuera del rango de 18 a 75 años | No es asegurable |
| «La suscripción automática requiere revisión» | La suma supera lo aprobable automáticamente | Recotice con la suma sugerida |
| «Los porcentajes deben sumar 100» | Los beneficiarios no suman 100 % | Ajuste los porcentajes |
| «Pago rechazado: fondos insuficientes…» | El medio de pago no tiene fondos | Use otro medio de pago |
| «El valor supera la suma asegurada del amparo» | El valor a liquidar es mayor que lo cubierto | Corrija el valor |
| «Reporte en cola de envío» (app) | No había señal al enviar | No haga nada: se envía solo |
| «Necesitamos su ubicación precisa» (app) | Se negó el permiso de ubicación | Toque «Abrir ajustes» y concédalo |
