**Equipo 7** · Oscar Rafael Saraza Briceño, David Gutiérrez, Juan Camilo Peña Perdomo  
**Versión:** cierre del Sprint 3 (noviembre de 2026)

---

## Contenido

1. [Introducción](#1-introducción)
2. [Portal web: ingreso](#2-portal-web-ingreso)
3. [Asesor comercial: cotizar, emitir y cobrar](#3-asesor-comercial-cotizar-emitir-y-cobrar)
4. [Analista: consulta y operación de pólizas](#4-analista-consulta-y-operación-de-pólizas)
5. [Analista: atención de siniestros](#5-analista-atención-de-siniestros)
6. [Analista de Solventa: socios, auditoría y operación](#6-analista-de-solventa-socios-auditoría-y-operación)
7. [Analista de un socio](#7-analista-de-un-socio)
8. [App del asegurado](#8-app-del-asegurado)
9. [Socios: integración por API](#9-socios-integración-por-api)
10. [Mensajes frecuentes](#10-mensajes-frecuentes)

Las capturas de este manual se tomaron del producto real, ejecutado con datos ficticios de prueba.

## 1. Introducción

Solventa es una aseguradora digital de seguros de vida para créditos hipotecarios. Tiene dos aplicaciones:

| Aplicación | Quién la usa | Para qué |
|---|---|---|
| **Portal web** | Asesor comercial | Cotizar, registrar el consentimiento del cliente, emitir la póliza y cobrar la primera prima |
| | Analista de operaciones de Solventa | Consultar y operar pólizas, atender siniestros, administrar socios, auditar decisiones y ver la operación |
| | Analista de un socio (banco) | Consultar las pólizas y los siniestros de su socio |
| **App Android** | Asegurado | Ver sus pólizas aun sin internet, reportar siniestros con fotos, seguir su estado y pedir asistencia |

**Requisitos:**
- **Portal:** un navegador actualizado y la dirección del portal que entrega Solventa.
- **App:** un teléfono Android 13 o superior. Para entrar con huella, el teléfono debe tener una huella registrada.

## 2. Portal web: ingreso

Todos los perfiles del portal entran por la misma pantalla.

1. Abra la dirección del portal.
2. Escriba su **Usuario Corporativo** (correo) y su **Contraseña**.
3. Abra su aplicación autenticadora (Google Authenticator, Microsoft Authenticator u otra) y escriba el **Código 2FA (TOTP)** de 6 dígitos.
4. Toque **«Ingresar al Cotizador»**. El portal lo lleva a la pantalla de inicio de su perfil.

![Ingreso al portal](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/w01-login.png)

Si el usuario, la contraseña o el código no son correctos, aparece **«Credenciales o código de verificación inválidos»**. El código cambia cada 30 segundos: use siempre el que está vigente. Después de 5 intentos fallidos la cuenta se bloquea 15 minutos.

![Error de ingreso](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/w20-login-error.png)

Para salir, toque **«Cerrar sesión»** arriba a la derecha.

## 3. Asesor comercial: cotizar, emitir y cobrar

El cotizador guía la venta en cinco pasos: **1. Identificación**, **2. Consentimiento**, **3. Cotización**, **4. Coberturas** y **5. Emisión y Pago**.

![Cotizador vacío](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/w02-cotizador-vacio.png)

### 3.1 Paso 1 · Identificación y datos del riesgo

1. En **«Datos del Titular Solicitante»** elija el tipo de documento y escriba el número, la fecha de nacimiento, los nombres, los apellidos, el celular y el correo. Debajo de la fecha, el portal calcula la edad: el cliente debe tener entre 18 y 75 años.
2. En **«Datos del crédito y riesgo a asegurar»** elija la entidad financiera y la ciudad, y escriba el monto del préstamo (mínimo $10.000.000), el plazo en meses (de 36 a 360) y el nivel de riesgo ocupacional (de 1 a 5).
3. Toque **«Validar y continuar →»**. Si el cliente es asegurable, el indicador cambia a **«Elegible»** y el portal pasa al consentimiento.

![Paso 1 diligenciado](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/w04-cotizador-paso1-lleno.png)

Si falta un dato, el portal dice **«No es posible continuar con la cotización»**, lista los campos por revisar y los marca.

![Campos que faltan](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/w03-cotizador-campos-faltantes.png)

Si el cliente está fuera del rango de edad, el portal lo indica y no deja continuar.

![Cliente fuera del rango de edad](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/w21-cliente-fuera-de-edad.png)

### 3.2 Paso 2 · Consentimiento de tratamiento de datos

La ley exige la autorización expresa del cliente antes de consultar su información financiera (Ley 1581 de 2012).

![Consentimiento pendiente](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/w05-consentimiento.png)

1. Elija la **vigencia del consentimiento** (15, 30, 60, 90 o 365 días).
2. Toque **«Solicitar código»**. El cliente recibe un código por SMS; pídale que se lo dicte.
3. Escriba el **código OTP**, revise la finalidad y el alcance, y marque la casilla **«El cliente autoriza de manera previa, expresa e informada…»**.
4. Toque **«Registrar consentimiento»**.

![Consentimiento diligenciado](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/w06-consentimiento-lleno.png)

El portal muestra el número del consentimiento, su vigencia y el **hash SHA-256 de auditoría**, que prueba que la autorización no se modificó.

![Consentimiento registrado](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/w07-consentimiento-registrado.png)

### 3.3 Paso 3 · Cotización

Con el consentimiento registrado, el portal calcula la prima y muestra tres planes: **Básico**, **Estándar** y **Premium**. El bloque **«Así se compone la prima mensual»** explica cada ajuste: tarifa base, edad, riesgo de ocupación, historial de pago y plan.

![Cotización completa](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/w10-cotizacion-completa.png)

Toque cada plan para comparar su prima:

| Plan Básico | Plan Premium |
|---|---|
| ![Plan Básico](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/w09-plan-basico.png) | ![Plan Premium](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/w08-plan-premium.png) |

**Rechazo de suscripción.** Si la suma pedida supera lo que se puede aprobar automáticamente para el perfil del cliente, aparece **«La suscripción automática requiere revisión»**, con el motivo y la **suma asegurada máxima aprobable**.

![Rechazo de suscripción](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/w18-rechazo-suscripcion.png)

Toque **«Recotizar con $X»** para ofrecerle al cliente esa suma en un solo clic.

![Cotización con la suma sugerida](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/w19-recotizado.png)

### 3.4 Paso 4 · Beneficiarios y firma

1. En **«Beneficiarios de la póliza»** escriba el nombre, el tipo y número de documento, el parentesco y el porcentaje de cada beneficiario. Toque **«Agregar beneficiario»** para sumar más (hasta 10).
2. Los porcentajes deben sumar 100 %. Mientras no sumen, el portal lo indica y no deja emitir.

| Porcentajes incompletos | Porcentajes correctos |
|---|---|
| ![Beneficiarios con error](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/w11-beneficiarios-error-porcentaje.png) | ![Beneficiarios correctos](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/w12-beneficiarios-ok.png) |

3. Toque **«Enviar código de firma»**. El titular recibe un código por SMS.
4. Escriba el **código de firma** y toque **«Emitir póliza»**.

![Firma de la póliza](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/w13-firma.png)

### 3.5 Paso 5 · Emisión y pago de la primera prima

El portal confirma **«Póliza emitida»** con su número, plan y vigencia, y abre el pago.

![Póliza emitida y pago](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/w14-poliza-emitida-pago.png)

1. Elija el **medio de pago**.
2. Toque **«Pagar $X»**.

Si el pago se rechaza, por ejemplo por fondos insuficientes, el portal lo indica: elija otro medio de pago y vuelva a pagar.

![Pago rechazado](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/w15-pago-rechazado.png)

Al aprobarse, aparece **«Pago aprobado · recibo N»** y la póliza queda activa. El portal usa una **clave de idempotencia**: si reintenta un pago, nunca se cobra dos veces.

![Venta completa con pago aprobado](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/w17-venta-completa.png)

## 4. Analista: consulta y operación de pólizas

La pantalla de inicio del analista es **«Pólizas»**. La barra superior muestra las secciones a las que tiene acceso.

### 4.1 Buscar pólizas

La consulta muestra las pólizas más recientes, con el documento del titular enmascarado.

![Consulta de pólizas](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/a01-polizas-lista.png)

1. En **Buscar** escriba un documento, un número de póliza, un socio o el nombre del titular. Puede filtrar por **Estado**.
2. Toque **«Buscar»**.

![Búsqueda por documento](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/a02-polizas-busqueda.png)

Si no hay resultados, toque **«Limpiar filtro»** para volver a la lista.

![Búsqueda sin resultados](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/a03-polizas-sin-resultados.png)

### 4.2 Ver el detalle de una póliza

Toque el **número de la póliza**. A la derecha se abre el detalle: titular (con correo, documento y teléfono enmascarados), plan y vigencia, suma asegurada y primas, beneficiarios, coberturas, historial de pagos y siniestros asociados.

![Detalle de la póliza](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/a04-poliza-detalle.png)

Toque **«Descargar carátula (PDF)»** para descargar el documento de la póliza. El enlace vence en 15 minutos.

![Descarga de la carátula](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/a05-poliza-caratula.png)

### 4.3 Endoso de beneficiarios

1. En **«Operaciones»** toque **«Endoso de beneficiarios»**.
2. Escriba los beneficiarios nuevos (deben sumar 100 %) y una **justificación** de al menos 20 caracteres.
3. Toque **«Registrar endoso»**. La póliza pasa a una nueva versión.

| Formulario | Endoso registrado |
|---|---|
| ![Endoso de beneficiarios](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/a06-endoso-beneficiarios.png) | ![Endoso registrado](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/a07-endoso-beneficiarios-registrado.png) |

### 4.4 Endoso de suma asegurada

1. Toque **«Endoso de suma asegurada»**.
2. Escriba la nueva suma, que debe ser menor que la actual, y la justificación. Bajar la suma no cambia la prima ni requiere una nueva suscripción.
3. Toque **«Registrar endoso»**.

| Formulario | Endoso registrado |
|---|---|
| ![Endoso de suma](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/a08-endoso-suma.png) | ![Suma actualizada](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/a09-endoso-suma-registrado.png) |

### 4.5 Auditoría de la póliza

Toque **«Auditoría»** en las operaciones para ver la historia completa de la póliza: emisión, cobros, endosos y cancelación, con fecha y responsable.

![Auditoría de la póliza](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/a10-poliza-auditoria.png)

### 4.6 Cancelar una póliza

1. Toque **«Cancelar póliza»** y escriba el motivo.
2. Toque **«Confirmar cancelación»**. Se devuelve al titular la prima de los días que faltan del mes pagado. La cancelación no se puede deshacer.

| Motivo | Póliza cancelada |
|---|---|
| ![Cancelar póliza](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/a11-cancelar-poliza.png) | ![Póliza cancelada](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/a13-poliza-cancelada.png) |

### 4.7 Reporte al regulador y al reasegurador

Solo para analistas de Solventa. Arriba de la consulta, elija el **mes del reporte** y toque **«CSV»** o **«PDF»** para descargarlo.

![Reporte regulatorio](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/a14-reporte-regulador.png)

## 5. Analista: atención de siniestros

### 5.1 Bandeja de siniestros

En **«Siniestros»** está la bandeja con los siniestros reportados: radicado, póliza, fecha, estado y responsable. Filtre por **Estado** (Reportado, En evaluación, Rechazado, Liquidado, Pagado). Los siniestros automáticos llevan la etiqueta **«Paramétrico»**.

![Bandeja de siniestros](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/c01-bandeja-siniestros.png)

### 5.2 Expediente

Toque el radicado para abrir el expediente: la póliza, el asegurado que reporta, la descripción, las fotos con su ubicación y hora, los documentos y el historial.

![Expediente del siniestro](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/c02-expediente.png)

Cada foto muestra su integridad:
- **«Íntegra: coincide con la huella»:** la foto no cambió desde que se recibió.
- **«Alterada»:** la foto no coincide con su huella; no la use como prueba.
- Avisos de **ubicación simulada** u **hora no confirmada**: tómelos en cuenta al dictaminar.

### 5.3 Tomar el caso y asignar perito

En **«Atender el siniestro»** elija, si hace falta, un **perito** para la inspección y toque **«Tomar el caso»**. El siniestro pasa a **En evaluación** y queda a su nombre.

![Caso tomado con perito](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/c03-caso-tomado.png)

### 5.4 Liquidar el amparo

1. Elija **«Liquidar el amparo»**, el **amparo** afectado y el **valor a pagar**.
2. Escriba la **justificación** (mínimo 20 caracteres). Queda registrada con su nombre, la fecha y la hora.
3. Toque **«Registrar dictamen»**.

El valor no puede superar la suma asegurada del amparo; si la supera, el portal lo indica.

| Valor mayor que el amparo | Liquidación correcta |
|---|---|
| ![Valor excedido](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/c04-dictamen-valor-excedido.png) | ![Liquidar](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/c05-dictamen-liquidar.png) |

Al registrarlo, el dictamen queda en **solo lectura** y el pago se ordena a los beneficiarios de la póliza. Si un pago falla, toque **«Reintentar los pagos rechazados»**.

![Dictamen registrado y pago](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/c06-dictamen-registrado.png)

### 5.5 Rechazar el amparo

Elija **«Rechazar el amparo»**, escriba la justificación y toque **«Registrar dictamen»**. El asegurado ve el motivo en su app.

| Expediente | Rechazo | Dictamen registrado |
|---|---|---|
| ![Expediente](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/c07-expediente-segundo.png) | ![Rechazar](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/c08-dictamen-rechazar.png) | ![Rechazado](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/c09-dictamen-rechazado.png) |

La bandeja refleja los estados nuevos y se puede filtrar por cada uno:

| Bandeja | Filtro «Rechazado» |
|---|---|
| ![Bandeja con dictámenes](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/c10-bandeja-dictaminados.png) | ![Filtro de rechazados](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/c11-bandeja-filtro-rechazados.png) |

## 6. Analista de Solventa: socios, auditoría y operación

Estas pestañas solo las ve el analista de Solventa.

### 6.1 Socios

La pestaña **«Socios»** lista los socios de distribución con su entorno (sandbox o producción), estado, cuota por hora y contacto enmascarado. Desde aquí se abre el contrato OpenAPI del canal de socios.

![Socios](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/s01-socios.png)

**Registrar un socio en sandbox.** Escriba el **nombre del socio** y el **correo de contacto** y toque **«Registrar en sandbox»**. Las credenciales (`client_id` y `client_secret`) se muestran **una sola vez**: cópielas con **«Copiar»**, entréguelas al socio por un canal seguro y toque **«Ya las guardé»**. En este manual el secreto aparece tapado.

![Socio registrado con sus credenciales](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/s02-socio-registrado-credenciales.png)

El socio queda en sandbox: puede cotizar, pero no emitir ni cobrar.

![Socio en sandbox](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/s03-socios-con-sandbox.png)

**Aprobar a producción.** Toque **«Aprobar a producción»** y confirme. El socio ya puede emitir pólizas.

| Confirmación | Socio aprobado |
|---|---|
| ![Aprobar](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/s04-aprobar-confirmacion.png) | ![Aprobado](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/s05-socio-aprobado.png) |

**Rotar credenciales.** Toque **«Rotar credenciales»** y confirme. El secreto anterior deja de servir y el nuevo se muestra una sola vez.

![Credenciales rotadas](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/s06-credenciales-rotadas.png)

**Revocar.** Toque **«Revocar»** y confirme. El socio ya no puede obtener tokens ni consultar.

| Confirmación | Socio revocado |
|---|---|
| ![Revocar](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/s07-revocar-confirmacion.png) | ![Revocado](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/s08-socio-revocado.png) |

### 6.2 Auditoría de decisiones

La pestaña **«Auditoría»** permite revisar cualquier decisión de suscripción.

![Auditoría](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/u01-auditoria.png)

1. Escriba el identificador de una cotización (`QUO-…`) o de un rechazo (`UWR-…`) y toque **«Buscar»**. El portal muestra las entradas y la salida de la decisión.
2. En una cotización, toque **«Recalcular»** para repetirla con las reglas vigentes. El resultado dice **«Coincide»** o **«No coincide»**.

| Cotización | Recálculo | Rechazo |
|---|---|---|
| ![Cotización](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/u02-auditoria-cotizacion.png) | ![Recálculo](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/u03-auditoria-recalculo.png) | ![Rechazo](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/u04-auditoria-rechazo.png) |

**Revocación del consentimiento.** Cuando un titular pide revocar su autorización, escriba su documento, toque **«Registrar revocación del consentimiento»** y confirme. Su consentimiento deja de servir para cotizar y sus datos se omiten en la auditoría.

| Confirmación | Revocación registrada |
|---|---|
| ![Confirmar revocación](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/u05-revocacion-confirmar.png) | ![Revocación registrada](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/u06-revocacion-registrada.png) |

### 6.3 Operación

La pestaña **«Operación»** muestra los indicadores del día, la latencia (p50, p95 y p99) frente a la meta y el estado de las dependencias. Se actualiza cada 30 segundos; toque **«Actualizar ahora»** para refrescarla.

![Operación](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/o01-operacion.png)

## 7. Analista de un socio

El analista de un banco aliado entra por la misma pantalla del portal. Solo ve **«Pólizas»** y **«Siniestros»**, y solo los de su socio: las pólizas vendidas por el portal de Solventa u otros socios no aparecen.

| Pólizas del socio | Siniestros del socio |
|---|---|
| ![Pólizas del socio](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/a15-analista-socio-polizas.png) | ![Siniestros del socio](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/a16-analista-socio-siniestros.png) |

## 8. App del asegurado

### 8.1 Instalación

Instale el archivo APK que entrega Solventa. Si Android lo pide, permita instalar aplicaciones de esa fuente.

### 8.2 Primer ingreso con contraseña y código

<table>
<tr>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m01-acceso-biometrico.png" alt="Acceso biométrico"></td>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m02-acceso-alternativo.png" alt="Acceso alternativo"></td>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m03-codigo-enviado.png" alt="Código enviado"></td>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m04-acceso-lleno.png" alt="Datos completos"></td>
</tr>
<tr>
<td>1. Toque «Ingresar con contraseña y código».</td>
<td>2. Escriba su correo y su contraseña.</td>
<td>3. Toque «Enviar código». Llega un SMS que vence en 5 minutos.</td>
<td>4. Escriba el código y toque «Ingresar».</td>
</tr>
</table>

Si el código o la contraseña no son correctos, la app lo indica. Después de 5 contraseñas equivocadas la cuenta se bloquea un tiempo; si escribe mal el código 3 veces, pida uno nuevo con **«Reenviar»**.

<table>
<tr><td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m49-ingreso-codigo-invalido.png" alt="Código inválido"></td><td></td><td></td><td></td></tr>
</table>

### 8.3 Ingreso con huella

<table>
<tr>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m05-activar-huella.png" alt="Activar huella"></td>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m14-ingreso-con-huella.png" alt="Ingreso con huella"></td>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m15-dialogo-huella.png" alt="Ingreso con huella"></td>
<td width="25%"></td>
</tr>
<tr>
<td>Tras el primer ingreso, la app pregunta «¿Activar ingreso con huella?». Toque «Activar» y confirme con su huella.</td>
<td colspan="2">Las próximas veces toque «Ingresar con huella» y ponga el dedo en el sensor. La huella sigue activa aunque cierre sesión.</td>
<td></td>
</tr>
</table>

### 8.4 Mis pólizas

La pantalla de inicio es su **billetera de seguros**: un carné por póliza con el plan, la suma asegurada y la vigencia, y la lista de todas sus pólizas.

<table>
<tr>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m07-polizas.png" alt="Billetera"></td>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m08-polizas-abajo.png" alt="Billetera, parte inferior"></td>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m09-coberturas.png" alt="Coberturas"></td>
<td width="25%"></td>
</tr>
<tr>
<td>Carné de la póliza, «Descargar carátula» (guarda el PDF en Descargas) y «Reportar un siniestro».</td>
<td>Abajo: sus pólizas, «Mis siniestros», «Asistencia», «Avisos», la última sincronización, «Cerrar sesión» y «Desactivar ingreso con huella».</td>
<td>Toque el carné para ver las coberturas; tóquelo otra vez para volver al frente.</td>
<td></td>
</tr>
</table>

**Sin conexión.** Si activó la huella, puede entrar y ver sus pólizas sin internet. La app muestra **«Sin conexión. Está viendo la copia guardada en este teléfono»**. La copia está cifrada y se actualiza sola cuando vuelve la señal.

<table>
<tr><td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m27-polizas-sin-conexion.png" alt="Pólizas sin conexión"></td><td></td><td></td><td></td></tr>
</table>

### 8.5 Reportar un siniestro

<table>
<tr>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m20-reporte-paso1.png" alt="Paso 1"></td>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m21-camara.png" alt="Cámara"></td>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m22-reporte-evidencia.png" alt="Evidencia"></td>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m23-reporte-paso2.png" alt="Paso 2"></td>
</tr>
<tr>
<td>1. Toque «Reportar un siniestro» y luego «Tomar una foto».</td>
<td>2. La cámara espera la ubicación («Ubicación lista»). Enfoque el daño y toque el disparador.</td>
<td>3. Puede tomar hasta 5 fotos. Cada una guarda dónde y cuándo se tomó, y no aparece en la galería. Toque «Continuar».</td>
<td>4. Paso 2: elija la póliza afectada y describa lo ocurrido.</td>
</tr>
<tr>
<td><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m25a-reporte-elegir-poliza.png" alt="Elegir póliza"></td>
<td><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m25-reporte-detalle-lleno.png" alt="Detalle completo"></td>
<td><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m26-constancia-oficial.png" alt="Constancia oficial"></td>
<td><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m26b-constancia-en-billetera.png" alt="Constancia en la billetera"></td>
</tr>
<tr>
<td>Elija la póliza en la lista.</td>
<td>5. Toque «Enviar reporte».</td>
<td>6. La app muestra la constancia oficial con el número de radicado.</td>
<td>La constancia también queda en la billetera, con «Ver el siniestro».</td>
</tr>
</table>

Si falta la póliza o la descripción, la app lo indica antes de enviar. Si deja un reporte a medias, la app lo guarda y ofrece **«Continuar el reporte del siniestro»**; también puede descartarlo.

<table>
<tr>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m24-reporte-faltan-datos.png" alt="Faltan datos"></td>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m44-continuar-reporte.png" alt="Continuar reporte"></td>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m45-descartar-reporte.png" alt="Descartar reporte"></td>
<td width="25%"></td>
</tr>
</table>

**Permisos.** La app pide la cámara y la ubicación precisa al tomar la primera foto. Si los niega, explica para qué los necesita y cómo concederlos con **«Abrir ajustes»**. El reporte se conserva tal como lo dejó.

<table>
<tr>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m42-permiso-ubicacion-sistema.png" alt="Permiso de ubicación"></td>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m43-permiso-ubicacion-negado.png" alt="Permiso negado"></td>
<td width="25%"></td><td width="25%"></td>
</tr>
</table>

### 8.6 Reportar sin señal

Si no hay conexión, el reporte queda **en cola de envío**, cifrado en el teléfono, con un **radicado provisional** (`OFF-…`). Se envía solo cuando vuelve la señal, aunque cierre la app, y el radicado provisional se reemplaza por el oficial.

<table>
<tr>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m28-reporte-en-cola.png" alt="Reporte en cola"></td>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m29-polizas-con-reporte-pendiente.png" alt="Reporte pendiente"></td>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m30-mis-siniestros-sin-conexion.png" alt="Mis siniestros sin conexión"></td>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m31-reporte-enviado-al-volver-senal.png" alt="Reporte enviado"></td>
</tr>
<tr>
<td>Constancia provisional.</td>
<td>La billetera ofrece «Ver el reporte en cola de envío».</td>
<td>En «Mis siniestros» aparece como «Pendiente de envío».</td>
<td>Al volver la señal, se envía solo y aparece la constancia oficial.</td>
</tr>
</table>

### 8.7 Mis siniestros y su estado

<table>
<tr>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m11-mis-siniestros-vacio.png" alt="Sin siniestros"></td>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m34-mis-siniestros.png" alt="Mis siniestros"></td>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m32-detalle-siniestro.png" alt="Detalle"></td>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m35-mis-siniestros-dictaminados.png" alt="Siniestros dictaminados"></td>
</tr>
<tr>
<td>Sin siniestros: «No registra siniestros en este momento».</td>
<td>Cada siniestro con su radicado, póliza, fecha y estado. Si fue enviado desde la cola dice «Reemplaza el radicado provisional».</td>
<td>Toque un siniestro para ver su historial.</td>
<td>Los estados cambian cuando Solventa lo atiende: Recibido, En evaluación, Aprobado, Rechazado o Pagado.</td>
</tr>
<tr>
<td><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m38-siniestro-pagado.png" alt="Siniestro pagado"></td>
<td><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m36-siniestro-rechazado.png" alt="Siniestro rechazado"></td>
<td><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m37-siniestro-rechazado-abajo.png" alt="Siniestro rechazado"></td>
<td><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m54-agregar-documentos.png" alt="Agregar documentos"></td>
</tr>
<tr>
<td>Pagado: el historial muestra cada etapa hasta el pago a los beneficiarios.</td>
<td colspan="2">Rechazado: la app muestra el motivo del rechazo y cómo pedir una revisión dentro de los 30 días siguientes.</td>
<td>En un siniestro abierto, «Agregar documentos» permite escanear hasta 10 páginas de soportes (requiere los servicios de Google en el teléfono).</td>
</tr>
</table>

Sin conexión, la lista muestra el último estado conocido.

### 8.8 Asistencia

<table>
<tr>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m12-asistencia.png" alt="Asistencia"></td>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m16-asistencia-prestadores.png" alt="Prestadores"></td>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m18-pedir-asistencia.png" alt="Pedir asistencia"></td>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m19-asistencia-enviada.png" alt="Solicitud recibida"></td>
</tr>
<tr>
<td>«Asistencia» muestra prestadores cercanos. Toque «Usar mi ubicación» o «Elegir ciudad».</td>
<td>Prestadores ordenados por cercanía, con «Llamar» y «Ver en el mapa». Filtre por servicio.</td>
<td>«Pedir asistencia»: elija la póliza, el servicio y, si quiere, describa qué pasó. Toque «Enviar solicitud».</td>
<td>La app indica el prestador más cercano y el tiempo estimado. Su ubicación solo se usa para la búsqueda y no se guarda.</td>
</tr>
</table>

### 8.9 Avisos

En **«Avisos»** active o desactive las notificaciones de **Siniestros**, **Vencimientos** y **Pagos**. Desde aquí también puede revocar la autorización de datos biométricos de la verificación de identidad.

<table>
<tr><td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m13-avisos.png" alt="Avisos"></td><td></td><td></td><td></td></tr>
</table>

### 8.10 Recuperar la contraseña

<table>
<tr>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m50-recuperar-contrasena.png" alt="Recuperar contraseña"></td>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m51-recuperar-codigo-enviado.png" alt="Código enviado"></td>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m52-recuperar-requisitos-ok.png" alt="Requisitos cumplidos"></td>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m53-contrasena-actualizada.png" alt="Contraseña actualizada"></td>
</tr>
<tr>
<td>1. En el acceso alternativo toque «¿Olvidó su contraseña?».</td>
<td>2. Escriba su correo y toque «Enviar código».</td>
<td>3. Escriba el código, la contraseña nueva (mínimo 8 caracteres, con letras y números) y su confirmación. Toque «Cambiar contraseña».</td>
<td>4. Por seguridad se cierran todas sus sesiones y se desactiva la huella. Vuelva a ingresar.</td>
</tr>
</table>

### 8.11 Tema oscuro, cerrar sesión y desactivar la huella

<table>
<tr>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m40-tema-oscuro.png" alt="Tema oscuro"></td>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m47-cerrar-sesion-dialogo.png" alt="Cerrar sesión"></td>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m48-sesion-cerrada.png" alt="Sesión cerrada"></td>
<td width="25%"><img src="https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/manual/m46-desactivar-huella.png" alt="Huella desactivada"></td>
</tr>
<tr>
<td>El ícono de la luna, arriba a la derecha, cambia entre tema claro y oscuro.</td>
<td>«Cerrar sesión» pide confirmación y cierra la sesión en el teléfono y en el servidor.</td>
<td>Al cerrar sesión se borran del teléfono la copia de sus pólizas y sus reportes.</td>
<td>«Desactivar ingreso con huella» quita la huella de este teléfono. La próxima vez entrará con contraseña y código.</td>
</tr>
</table>

## 9. Socios: integración por API

Los socios de distribución integran la venta del seguro en su propio canal con la API B2B. El analista de Solventa entrega las credenciales al registrar al socio ([sección 6.1](#61-socios)).

1. **Obtener un token:** `POST /api/v1/quote-edge/auth/token` con el `client_id` y el `client_secret` (OAuth2 client credentials). El token dura 60 minutos.
2. **Cotizar:** `POST /api/v1/quote-edge/quotes` con el token y una cabecera `Idempotency-Key` única por solicitud. Si reintenta con la misma clave, recibe la misma cotización sin duplicarla.
3. **Emitir:** `POST /api/v1/quote-edge/policies` con la cotización aceptada. Solo en producción.
4. **Consultar:** `GET /api/v1/quote-edge/quotes` y `GET /api/v1/quote-edge/policies`.

**Cuota.** Cada respuesta trae las cabeceras `X-RateLimit-*` con el límite, lo que queda y cuándo se renueva. Al superar la cuota, la API responde **429** con `Retry-After`: espere ese tiempo antes de reintentar.

## 10. Mensajes frecuentes

| Mensaje | Qué significa | Qué hacer |
|---|---|---|
| «Credenciales o código de verificación inválidos» | Usuario, contraseña o código incorrectos | Revise los datos y use un código vigente |
| «Cuenta bloqueada por seguridad…» | Demasiados intentos fallidos | Espere el tiempo indicado |
| «Error de comunicación con el servidor…» | Sin conexión con el servidor | Revise su internet e intente de nuevo |
| «No es posible continuar con la cotización» | Faltan datos o el cliente no es asegurable | Corrija los campos indicados |
| «La suscripción automática requiere revisión» | La suma supera lo aprobable automáticamente | Recotice con la suma sugerida |
| «Los porcentajes deben sumar 100» | Los beneficiarios no suman 100 % | Ajuste los porcentajes |
| «Pago rechazado: fondos insuficientes…» | El medio de pago no tiene fondos | Use otro medio de pago |
| «El valor supera la suma asegurada del amparo» | El valor a liquidar es mayor que lo cubierto | Corrija el valor |
| «Los datos ingresados no son válidos…» (app) | Correo, contraseña o código incorrectos | Revise los datos o pida un código nuevo |
| «Reporte en cola de envío» (app) | No había señal al enviar | No haga nada: se envía solo |
| «Necesitamos su ubicación precisa» (app) | Se negó el permiso de ubicación | Toque «Abrir ajustes» y concédalo |
