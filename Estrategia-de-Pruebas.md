# Estrategia de Pruebas

**Proyecto:** Solventa  
**Equipo:** Equipo 7  
**Curso:** MISW4501 Proyecto Final  
**Entrega:** Semana 2  
**Versión del documento:** 1.0

## 1. Aplicación bajo pruebas

### 1.1 Nombre de la aplicación

**Solventa**

### 1.2 Versión

**Prototipo académico — Proyecto Final I, línea base de la Semana 2.**

La estrategia evolucionará durante las ocho semanas. Las herramientas, los ambientes y los modelos que todavía estén pendientes se actualizarán cuando el equipo tome y documente las decisiones correspondientes.

### 1.3 Descripción

Solventa es una plataforma digital de seguros diseñada desde cero para ofrecer cotización, suscripción, emisión, consulta de pólizas y atención de siniestros mediante tres canales: una aplicación web, una aplicación móvil Android y API para socios de distribución. Su propuesta de valor incluye la venta de seguros embebida en canales de bancos, aerolíneas, comercios electrónicos, *fintech* y *retailers*.

La solución utiliza información del cliente, datos financieros autorizados y reglas de rating y suscripción para calcular ofertas. También depende de servicios externos como Open Finance, Open Data, verificación de identidad, pagos y firma electrónica. Para el alcance académico estas dependencias se representarán mediante simuladores configurables, sin utilizar datos personales reales ni ejecutar transacciones financieras reales.

La aplicación bajo pruebas corresponde al incremento comprometido para el Proyecto Final I. Este incremento está formado por siete features *Must have*, estimadas en 50 puntos, y por los componentes técnicos necesarios para ejecutar sus recorridos de extremo a extremo.

### 1.4 Funcionalidades core

| ID | Funcionalidad comprometida | Canal | Resultado principal por validar |
|---|---|---|---|
| FE-WEB-01 | Cotizador asistido con perfilamiento y explicación del precio | Web | El asesor obtiene una cotización explicable y se respeta el consentimiento del cliente. |
| FE-WEB-02 | Emisión de póliza con cobro y firma | Web | Una cotización aceptada se convierte en una póliza sin cobros ni emisiones duplicadas. |
| FE-WEB-03 | Consulta y detalle de póliza | Web | El analista encuentra una póliza autorizada y consulta sus datos completos. |
| FE-WEB-06 | Cotización embebida mediante API de socios | API | Un socio autenticado recibe una cotización válida dentro del presupuesto de latencia. |
| FE-MOV-02 | Acceso biométrico con huella o rostro | Móvil | El cliente accede mediante biometría y dispone de un mecanismo alternativo seguro. |
| FE-MOV-03 | Billetera de pólizas con modo sin conexión | Móvil | El cliente consulta una copia local cifrada e identifica la fecha de sincronización. |
| FE-MOV-06 | Reporte de siniestro con evidencia geoetiquetada | Móvil | El cliente registra un siniestro con fotografías, ubicación y manejo de reintentos. |

Las pruebas se concentrarán inicialmente en cuatro recorridos integrales:

1. Cotización asistida, suscripción y emisión simplificada.
2. Cotización embebida mediante la API de socios.
3. Consulta y detalle de póliza.
4. Acceso móvil, consulta sin conexión y reporte de siniestro.

Las features *Should have* y *Could have* solo ingresarán a la ejecución de pruebas cuando sean incorporadas al incremento y no comprometan la validación del alcance *Must have*.

### 1.5 Diagrama de arquitectura

El siguiente modelo identifica los componentes que deben poder probarse de manera aislada y conjunta. Es una vista conceptual para la estrategia de pruebas; no sustituye la visión de arquitectura ni establece todavía un estilo arquitectónico definitivo.

<img width="1801" height="1051" alt="07_Diagrama_Componentes_Pruebas_Solventa" src="https://github.com/user-attachments/assets/703e833a-f57a-414b-be27-3ee6f98f2558" />

Los componentes bajo prueba son:

- cliente web;
- cliente móvil Android;
- API para clientes y socios;
- autenticación y autorización;
- capacidades de cotización, rating, suscripción, emisión, pólizas y siniestros;
- persistencia y sincronización;
- adaptadores y simuladores de terceros;
- configuración de infraestructura y canalización de integración continua.

Cuando la visión de arquitectura sea aprobada, este modelo se reemplazará por el enlace y la imagen de su vista de componentes vigente.

### 1.6 Diagrama de contexto

<img width="1801" height="1051" alt="07_Diagrama_Contexto_Pruebas_Solventa" src="https://github.com/user-attachments/assets/daf786ee-51bd-4151-bda5-37e4cd90387d" />

Para las pruebas, los actores externos se representarán mediante identidades y datos sintéticos. Las dependencias de Open Finance, Open Data, KYC, pagos y firma electrónica se sustituirán por simuladores capaces de generar respuestas exitosas, errores, latencia y falta de disponibilidad.

### 1.7 Modelo de datos

El modelo siguiente contiene las entidades mínimas necesarias para diseñar datos de prueba sobre los recorridos comprometidos. Es conceptual y deberá alinearse con el modelo de información de la visión de arquitectura cuando este sea aprobado.

<img width="1801" height="1051" alt="07_Modelo_Datos_Pruebas_Solventa" src="https://github.com/user-attachments/assets/685f74f3-c324-471e-a7aa-ef14d068ef45" />

Los datos de prueba incluirán casos válidos, inválidos, incompletos, duplicados, vencidos y no autorizados. No se utilizarán documentos, fotografías, credenciales, datos biométricos ni medios de pago reales. Los datos sensibles sintéticos se conservarán únicamente durante el tiempo requerido por la prueba.

### 1.8 Modelo de GUI

<img width="1801" height="1051" alt="07_Modelo_GUI_Pruebas_Solventa" src="https://github.com/user-attachments/assets/935392c1-e196-4389-96d0-9db4045bc1a6" />
La estrategia cubre las siguientes superficies de interfaz:

| Canal | Vistas o interacciones mínimas bajo prueba |
|---|---|
| Web | Inicio de sesión; captura y consulta de consentimiento; formulario de cotización; explicación del precio; confirmación de emisión y pago; búsqueda y detalle de póliza; mensajes de error y estados degradados. |
| Móvil Android | Acceso biométrico; acceso alternativo; billetera de pólizas; indicador de última sincronización; captura de fotografías; permisos de cámara y ubicación; envío o encolamiento de siniestro; confirmación del radicado. |
| API de socios | Autenticación; validación de contrato; solicitud y respuesta de cotización; control de cuota; errores; idempotencia y aislamiento entre socios. |

Los prototipos visuales se enlazarán en esta sección cuando sean aprobados. Antes de ello, los criterios de aceptación del backlog constituyen la referencia funcional para diseñar las pruebas de interfaz.

## 2. Contexto de la estrategia de pruebas

### 2.1 Objetivos

| ID | Objetivo de prueba | Evidencia esperada |
|---|---|---|
| OP-01 | Detectar tempranamente defectos en reglas de negocio, validaciones, manejo de errores e idempotencia. | Resultados repetibles de pruebas unitarias y de módulo asociados a los cambios implementados. |
| OP-02 | Comprobar los criterios de aceptación de las siete features *Must have* en los canales web, móvil y API. | Casos funcionales manuales o automáticos con resultado y evidencia. |
| OP-03 | Verificar la integración entre clientes, backend, persistencia y simuladores de terceros en los cuatro recorridos prioritarios. | Ejecuciones integrales en un ambiente controlado con datos sintéticos. |
| OP-04 | Evaluar los requisitos de latencia, escalabilidad, disponibilidad y seguridad relevantes para el incremento construido. | Métricas, registros, reportes y resultados de pruebas no funcionales. |
| OP-05 | Evaluar usabilidad básica e internacionalización de los clientes web y móvil. | Hallazgos registrados, correcciones realizadas o decisiones justificadas. |
| OP-06 | Mantener una base automática de regresión que pueda ejecutarse de forma repetible durante el proyecto. | Suite ejecutable localmente y, cuando el ambiente esté disponible, desde integración continua. |

Esta estrategia busca combinar prevención y detección. Las pruebas automáticas protegerán reglas y recorridos repetibles; las pruebas manuales y exploratorias se concentrarán en comportamiento visual, experiencia, permisos del dispositivo y situaciones difíciles de automatizar. Los experimentos de arquitectura complementarán, pero no reemplazarán, las pruebas del producto.

### 2.2 Duración de la iteración de pruebas

El proyecto se ejecuta del **3 de agosto al 27 de septiembre de 2026**. La estrategia se define en la Semana 2 y se ejecuta incrementalmente desde la Semana 3 hasta el cierre:

| Periodo | Actividad de pruebas |
|---|---|
| Semana 2 — 10 al 16 de agosto | Definición de componentes, alcance, tipos de prueba y distribución del esfuerzo. |
| Semana 3 — 17 al 23 de agosto | Selección de frameworks, preparación de ambientes, datos sintéticos y pruebas base. |
| Semanas 4 y 5 — 24 de agosto al 6 de septiembre | Pruebas unitarias y de módulo junto con cada incremento; primeras pruebas integrales. |
| Semanas 6 y 7 — 7 al 20 de septiembre | Regresión, pruebas integrales, rendimiento, seguridad, usabilidad e internacionalización. |
| Semana 8 — 21 al 27 de septiembre | Estabilización, repetición de la regresión, cierre de defectos críticos y consolidación de evidencias. |

Cada integrante dispone de al menos **15 horas semanales**, para una capacidad conjunta máxima de **60 horas-persona por semana**. La prueba se realizará durante el desarrollo y no solamente al finalizar cada recorrido. La asignación concreta se ajustará en la planificación semanal según el incremento efectivamente construido.

### 2.3 Presupuesto de pruebas

#### 2.3.1 Recursos humanos

| Integrante | Capacidades principales aprovechables en pruebas | Disponibilidad de referencia |
|---|---|---|
| Keneth Bravo | Arquitectura, backend, revisión de trazabilidad entre requisitos, decisiones y evidencia. | Mínimo 15 horas semanales para el conjunto de actividades del proyecto. |
| Oscar Saraza | DevOps, infraestructura, backend, automatización y ambientes. | Mínimo 15 horas semanales para el conjunto de actividades del proyecto. |
| David Gutiérrez | Backend, datos, calidad y rendimiento. | Mínimo 15 horas semanales para el conjunto de actividades del proyecto. |
| Juan Camilo Peña | Clientes web y móvil, experiencia de usuario y recorridos de interfaz. | Mínimo 15 horas semanales para el conjunto de actividades del proyecto. |

La calidad es responsabilidad de todo el Equipo 7. Quien implementa un cambio debe acompañarlo con las pruebas correspondientes; otro integrante debe revisar los casos críticos o la evidencia antes de declarar terminado el trabajo. Los roles orientan la asignación, pero no crean silos ni sustituyen la responsabilidad conjunta.

#### 2.3.2 Recursos computacionales

> **Pendiente de levantamiento con el Equipo 7.** Esta sección se completará con los recursos reales disponibles. No se asumirán modelos de computador, teléfonos, sistemas operativos ni capacidades que los integrantes todavía no hayan confirmado.

Cada integrante debe proporcionar la siguiente información:

| Integrante | Computador: marca/modelo | Sistema operativo | Procesador | Memoria RAM | Celular: marca/modelo | Versión de Android | Recursos adicionales o restricciones |
|---|---|---|---|---:|---|---|---|
| Keneth Bravo | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente |
| Oscar Saraza | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente |
| David Gutiérrez | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente |
| Juan Camilo Peña | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente |

También se debe confirmar colectivamente:

- disponibilidad de dispositivos Android físicos y posibilidad de utilizar emuladores;
- navegadores y versiones que se incluirán en las pruebas web;
- créditos, cuenta y límites del ambiente AWS autorizado;
- capacidad disponible para ejecutar pruebas de carga;
- herramientas gratuitas o académicas disponibles para API, rendimiento y seguridad;
- restricciones de red, almacenamiento o permisos de instalación.

Hasta completar este inventario se mantienen únicamente estas restricciones conocidas: no se utilizarán datos reales ni proveedores productivos; las pruebas de carga no se dirigirán contra servicios de terceros; y el costo de infraestructura deberá permanecer dentro de los recursos autorizados para el proyecto académico.

#### 2.3.3 Recursos económicos para la contratación de servicios o personal

El proyecto no dispone de un presupuesto independiente para contratar personal especializado ni servicios de prueba comerciales. Se priorizarán herramientas gratuitas o de código abierto, capacidades incluidas en el entorno académico y créditos cloud autorizados. Si una prueba requiere un servicio de pago no disponible, el equipo utilizará un simulador reproducible y documentará la limitación.

### 2.4 TNT: técnicas, niveles y tipos de pruebas

#### 2.4.1 Técnicas de prueba

| Técnica | Aplicación en Solventa | Objetivos relacionados |
|---|---|---|
| Partición de equivalencia | Separar entradas válidas, inválidas, incompletas, autorizadas y no autorizadas en formularios y API. | OP-01, OP-02 |
| Análisis de valores límite | Validar montos, longitudes, fechas, cuotas, cantidad de fotografías, tiempos máximos y número de reintentos. | OP-01, OP-02 |
| Tablas de decisión | Cubrir combinaciones de consentimiento, perfil disponible, resultado de suscripción, pago y estado de póliza. | OP-01, OP-02 |
| Transición de estados | Verificar los estados de cotización, póliza, pago, sesión, sincronización y siniestro, incluyendo reintentos. | OP-01, OP-03 |
| Pruebas basadas en riesgos | Priorizar dinero, identidad, datos sensibles, idempotencia, dependencia de terceros y recorridos *Must have*. | OP-02, OP-03, OP-04 |
| Pruebas exploratorias | Buscar fallos de interacción, mensajes, permisos móviles, conectividad intermitente y estados degradados. | OP-02, OP-05 |
| Caja blanca | Cubrir ramas relevantes de reglas, validaciones y manejo de excepciones en componentes implementados. | OP-01, OP-06 |
| Caja negra | Validar contratos y criterios de aceptación desde las interfaces públicas sin depender de la implementación. | OP-02, OP-03 |

#### 2.4.2 Niveles de prueba

| Nivel exigido | Alcance en Solventa | Ejemplos |
|---|---|---|
| Unitario | Unidades pequeñas y determinísticas sin red, persistencia ni terceros reales. | Reglas de rating y suscripción, validadores, permisos, transformaciones, idempotencia, cifrado y selección de estados. |
| Módulo | Un componente completo con sus colaboradores inmediatos controlados mediante dobles, contenedores o bases efímeras. | API y persistencia; módulo de cotización; repositorio móvil y almacenamiento local; componente web y servicio simulado. |
| Integral | Recorrido que atraviesa canales, backend, persistencia y simuladores desplegados en un ambiente controlado. | Cotizar y emitir; cotización de socio; consultar póliza; autenticarse, consultar sin conexión y reportar un siniestro. |

La mayor cantidad de casos estará en el nivel unitario, los contratos y reglas de integración se validarán en el nivel de módulo y un conjunto menor de pruebas integrales cubrirá los recorridos críticos. Esta distribución permite detectar fallos pronto y controlar el costo de mantener pruebas de extremo a extremo.

#### 2.4.3 Tipos de pruebas

| Tipo exigido | Alcance y ejemplos para Solventa | Modalidad | Objetivos relacionados |
|---|---|---|---|
| Manuales | Validación exploratoria de recorridos, mensajes, estados degradados, permisos de cámara/ubicación/biometría y revisión de la explicación del precio. | Manual y registrada | OP-02, OP-05 |
| Automáticas | Regresión de unidades, módulos, contratos de API y recorridos estables de web y móvil. | Automática | OP-01, OP-02, OP-03, OP-06 |
| Rendimiento | Latencia p95/p99 de cotización y consulta, comportamiento bajo crecimiento de carga y degradación de terceros simulados. | Automática en ambiente controlado | OP-04 |
| Usabilidad | Facilidad para completar cotización, consulta y reporte de siniestro; claridad de errores, estados y permisos; navegación básica con teclado en web. | Principalmente manual | OP-05 |
| Seguridad | Autenticación, autorización por alcance, aislamiento entre socios, consentimiento, manejo de sesión, datos locales cifrados, entradas maliciosas y ausencia de secretos en repositorio o registros. | Manual y automática | OP-01, OP-02, OP-04 |
| Internacionalización | Externalización de textos, formatos de fecha, número y moneda; ausencia de texto cortado al cambiar longitud o configuración regional; preparación para localización sin afirmar que otros países ya están implementados. | Manual y automática | OP-05 |

Los seis atributos de calidad se cubren de la siguiente manera:

| Atributo | Tratamiento dentro de la estrategia |
|---|---|
| Latencia | Pruebas de rendimiento sobre cotización embebida, cotización asistida y consulta de póliza. |
| Escalabilidad | Carga creciente y observación de capacidad en el ambiente autorizado. |
| Disponibilidad | Inyección controlada de demora, error y caída en simuladores; validación de respuesta degradada. |
| Seguridad | Pruebas de acceso, aislamiento, consentimiento, protección de datos y trazabilidad. |
| Facilidad de modificación | Regresión localizada al cambiar una regla de rating o suscripción y observación del alcance del cambio. |
| Facilidad de integración | Validación de contratos y configuración necesaria para incorporar un socio simulado. |

### 2.5 Distribución de esfuerzo

La prueba se integra al trabajo semanal. No se reservará una fase final aislada para encontrar todos los defectos. La siguiente distribución expresa la proporción del **esfuerzo de pruebas**, no del esfuerzo total del proyecto:

| Actividad | Porcentaje del esfuerzo de pruebas | Aplicación principal |
|---|---:|---|
| Diseño y mantenimiento de casos, datos y trazabilidad | 15 % | Refinar criterios, preparar datos sintéticos y relacionar evidencia con features y requisitos de calidad. |
| Pruebas unitarias | 25 % | Reglas de negocio, validaciones, transformaciones y manejo de errores. |
| Pruebas de módulo y contratos | 20 % | Componentes web, móvil, backend, persistencia, API y simuladores. |
| Pruebas integrales y regresión | 20 % | Cuatro recorridos prioritarios del alcance comprometido. |
| Rendimiento y disponibilidad | 8 % | Latencia, carga y fallos controlados. |
| Seguridad | 7 % | Acceso, aislamiento, consentimiento, datos y análisis automatizable. |
| Usabilidad e internacionalización | 5 % | Revisión de interfaces, formatos y adaptación de textos. |
| **Total** | **100 %** | — |

Como referencia de capacidad, el equipo dispone de hasta 60 horas-persona por semana para todas las actividades. Durante las Semanas 3 a 5 se reservarán aproximadamente entre 10 y 15 horas-persona semanales para preparación, automatización y pruebas continuas. Durante las Semanas 6 y 7 el esfuerzo de pruebas podrá aumentar hasta entre 18 y 24 horas-persona semanales para integración y validación no funcional. En la Semana 8 se priorizarán regresión, corrección de defectos bloqueantes y consolidación de evidencias.

La estrategia se considerará aplicada cuando cada incremento terminado deje evidencia de pruebas en el nivel que corresponda, los cuatro recorridos prioritarios puedan repetirse en el ambiente acordado y no permanezcan defectos bloqueantes conocidos que impidan la demostración final.