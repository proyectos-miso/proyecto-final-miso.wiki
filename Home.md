# Proyecto Solventa

## Equipo 7

Solventa es una propuesta de aseguradora digital basada en servicios en la nube, Open Finance y Open Data. El proyecto contempla aplicaciones web y móvil, considerando atributos de calidad como seguridad, disponibilidad, escalabilidad, latencia, facilidad de modificación y facilidad de integración.

## Proyecto Final 2

Flujo de trabajo y estrategia de versionamiento del equipo: [GitFlow](https://github.com/proyectos-miso/proyecto-final-miso/wiki/GitFlow)

Proceso de integración y despliegue continuos: [Pipeline CI/CD](https://github.com/proyectos-miso/proyecto-final-miso/wiki/Pipeline-CI-CD)

Documentación del producto: [Documentación técnica](https://github.com/proyectos-miso/proyecto-final-miso/wiki/Documentacion-Tecnica) · [Manual de usuario](https://github.com/proyectos-miso/proyecto-final-miso/wiki/Manual-de-Usuario)

### Cierre del proyecto · Semana 8 (sustentación y entrega final)

- **Cierre del tablero del proyecto:** los tres sprints quedaron cerrados con todas sus historias y tareas terminadas: 28 historias de usuario, 63 puntos y valor 100 (Sprint 1: 11 historias y 24 puntos; Sprint 2: 11 historias y 25 puntos; Sprint 3: 6 historias y 14 puntos). No quedan issues abiertos en el repositorio. Tablero: https://github.com/users/oscarsaraza/projects/5

  Las 28 historias en Done, con sus tareas al 100 %:

  ![Historias del proyecto terminadas](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/semana8/tablero-historias-terminadas.png)

  Roadmap del proyecto:

  ![Roadmap de los tres sprints](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/semana8/roadmap-sprints.png)

  Velocidad del equipo por sprint:

  ![Velocity chart final](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/semana8/velocity-final.png)

  Valor entregado por sprint:

  ![Value chart final](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/semana8/value-final.png)

  Burndown del último sprint:

  ![Burndown del Sprint 3](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/semana8/burndown-sprint3.png)

  Release burndown del proyecto:

  ![Release burndown](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/semana8/release-burndown.png)

- **Sustentación del producto y video con evidencias del proceso y el producto final desarrollado:** [https://voicethread.com/myvoice/thread/34861942/199126058](https://voicethread.com/myvoice/thread/34861942/199126058)

- **Documentación y entregables finales:**
  - Documentación técnica: https://github.com/proyectos-miso/proyecto-final-miso/wiki/Documentacion-Tecnica
  - Manual de usuario: https://github.com/proyectos-miso/proyecto-final-miso/wiki/Manual-de-Usuario
  - Proceso de integración y despliegue continuos: https://github.com/proyectos-miso/proyecto-final-miso/wiki/Pipeline-CI-CD
  - Flujo de trabajo y versionamiento: https://github.com/proyectos-miso/proyecto-final-miso/wiki/GitFlow
  - Retrospectivas: [Sprint 1](https://github.com/proyectos-miso/proyecto-final-miso/wiki/Retrospectiva-Sprint-1), [Sprint 2](https://github.com/proyectos-miso/proyecto-final-miso/wiki#sprint-2--semana-4-cierre-del-sprint) y [Sprint 3](https://github.com/proyectos-miso/proyecto-final-miso/wiki/Retrospectiva-Sprint-3)
  - Versión final: https://github.com/proyectos-miso/proyecto-final-miso/releases/tag/v0.4.0

### Sprint 3 · Semana 7 (cierre del sprint y entrega final)

#### Evidencias de avance DevOps

- **Commits / pull requests:** las historias del Sprint 3 se integraron a `dev` mediante pull requests con la revisión de otro integrante y el CI en verde, y pasaron a `main` con pull requests de `dev` a `main`. Pull requests: https://github.com/proyectos-miso/proyecto-final-miso/pulls?q=is%3Apr. Commits: https://github.com/proyectos-miso/proyecto-final-miso/commits/dev/

- **Flujo de trabajo y estrategia de versionamiento:** [GitFlow](https://github.com/proyectos-miso/proyecto-final-miso/wiki/GitFlow) y gráfica de red: https://github.com/proyectos-miso/proyecto-final-miso/network. Proceso de integración y despliegue: [Pipeline CI/CD](https://github.com/proyectos-miso/proyecto-final-miso/wiki/Pipeline-CI-CD). Versión del cierre del Sprint 3: [v0.4.0](https://github.com/proyectos-miso/proyecto-final-miso/releases/tag/v0.4.0)

- **Ejecución de pruebas:** cada ejecución del CI publica el resumen de pruebas de backend, web y móvil y guarda sus reportes JUnit; el despliegue a AWS termina con una prueba de humo en producción. En la ejecución del 20 de noviembre en `dev` pasaron 793 pruebas del backend, 222 del portal web y 644 de la app, sin fallos: https://github.com/proyectos-miso/proyecto-final-miso/actions/runs/44810693834

  Resumen de pruebas al cierre del Sprint 3:

  ![Resumen de pruebas del CI](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/sprint3/pruebas-sprint3.png)

- **Peer review (opcional):** https://github.com/proyectos-miso/proyecto-final-miso/pulls?q=is%3Apr+is%3Amerged+review%3Aapproved

- **Revisión automática de código (opcional):** SonarCloud con el quality gate «Sonar way» en cada ejecución del CI: https://sonarcloud.io/project/overview?id=proyectos-miso_proyecto-final-miso

#### Evidencias de cierre del sprint

- **Burndown chart:** historias del Sprint 3 (2 al 22 de noviembre) frente a los días del sprint; las 6 historias quedaron terminadas. Gráfica en vivo: https://github.com/users/oscarsaraza/projects/5/insights/7

  ![Burndown chart del Sprint 3](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/sprint3/burndown-sprint3.png)


- **Velocity chart:** puntos planeados frente a terminados por sprint: 24 en el Sprint 1, 25 en el Sprint 2 y 14 en el Sprint 3. Gráfica en vivo: https://github.com/users/oscarsaraza/projects/5/insights/4

  ![Velocity chart](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/sprint3/velocity-sprint3.png)


- **Value chart:** valor de negocio entregado por las historias terminadas: 40 en el Sprint 1, 36 en el Sprint 2 y 24 en el Sprint 3. Gráfica en vivo: https://github.com/users/oscarsaraza/projects/5/insights/3

  ![Value chart](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/sprint3/value-sprint3.png)


- **Release burndown chart:** puntos pendientes del proyecto al cierre de cada sprint, planeado frente a real. Las 28 historias (63 puntos) quedaron terminadas al cierre del Sprint 3:

  ![Release burndown chart](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/sprint3/release-burndown-sprint3.png)

- **Code coverage chart:** líneas por cubrir frente a líneas cubiertas por las pruebas de backend, web y móvil, analizadas en SonarCloud con cada integración a `main`. Durante el proyecto el código creció de unas 4.500 a 15.030 líneas por cubrir y las líneas cubiertas crecieron al mismo ritmo: la cobertura quedó en 90,1 % el 20 de noviembre. Gráfica en vivo: https://sonarcloud.io/project/activity?id=proyectos-miso_proyecto-final-miso&graph=coverage

  ![Code coverage chart](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/sprint3/cobertura-sprint3.png)


- **Retrospectiva:** resultado del sprint, seguimiento de lo acordado en el Sprint 2, qué salió bien, qué no salió bien y qué aprendimos: [Retrospectiva del Sprint 3](https://github.com/proyectos-miso/proyecto-final-miso/wiki/Retrospectiva-Sprint-3)

#### Documentación del producto final

- **Documentación técnica del producto:** arquitectura del sistema, backend hexagonal por módulo, API por canal, modelo de datos, portal web, app Android, seguridad, infraestructura en AWS, integración y despliegue continuos, pruebas, ejecución en local, configuración y decisiones de arquitectura: [Documentación técnica](https://github.com/proyectos-miso/proyecto-final-miso/wiki/Documentacion-Tecnica)

- **Instructivo de usuario:** manual de usuario completo, con capturas del producto real, de todas las pantallas del portal web (asesor, analista de operaciones, analista de Solventa y analista de un socio) y de la app del asegurado, más la integración por API de los socios: [Manual de usuario](https://github.com/proyectos-miso/proyecto-final-miso/wiki/Manual-de-Usuario)

#### Tablero y video

- **Tablero del proyecto:** los tres sprints con sus historias, tareas y responsables: https://github.com/users/oscarsaraza/projects/5

  ![Tablero del proyecto](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/sprint3/tablero-sprint3.png)


- **Video con evidencias incluida la funcionalidad:** https://voicethread.com/myvoice/thread/34796015

### Sprint 3 · Semana 6

- **Parametrización de integración continua / despliegue continuo:** el proceso completo, con las etapas, las condiciones para fusionar y desplegar y sus evidencias, está en la página [Pipeline CI/CD](https://github.com/proyectos-miso/proyecto-final-miso/wiki/Pipeline-CI-CD). 
  - La infraestructura y los flujos continúan operando con la configuración establecida anteriormente: revisión obligatoria de PRs por al menos un integrante del grupo, análisis de SonarCloud, validación de políticas y gates SDD, aprobación manual obligatoria antes del despliegue a AWS, y prueba de humo final.

- **Sprint Backlog y asignación por integrante:** historias del Sprint 3 asignadas a cada integrante en el tablero: https://github.com/users/oscarsaraza/projects/5. 
  - En este punto la totalidad de las historias de usuario asignadas han sido implementadas e integradas a la rama de desarrollo "dev".

- **Commits / pull requests:**
  - Commits en `dev`: https://github.com/proyectos-miso/proyecto-final-miso/commits/dev/. 
  - Pull requests: https://github.com/proyectos-miso/proyecto-final-miso/pulls?q=is%3Apr. 

- **Flujo de trabajo y estrategia de versionamiento:** https://github.com/proyectos-miso/proyecto-final-miso/network

- **Ejecución de pruebas:** cada ejecución del CI publica el resumen de pruebas de backend, web y móvil con sus reportes JUnit y de cobertura. 

  - Ejecuciones del CI: https://github.com/proyectos-miso/proyecto-final-miso/actions/workflows/ci.yml. 
  - Ejemplo de ejecución exitosa en `dev`: https://github.com/proyectos-miso/proyecto-final-miso/actions/runs/43737220503
    - **Backend:** 471 pruebas unitarias y de integración aprobadas.
    - **Web:** 160 pruebas aprobadas en 24 suites (Vitest).
    - **Móvil:** 467 pruebas aprobadas (JUnit, Robolectric y Compose).

- **Peer review (opcional):** https://github.com/proyectos-miso/proyecto-final-miso/pulls?q=is%3Apr+review%3Aapproved

- **Revisión automática de código (opcional):** SonarCloud con el quality gate «Sonar way» en cada ejecución del CI: https://sonarcloud.io/project/overview?id=proyectos-miso_proyecto-final-miso&branch=main.

- **Burndown chart:** historias del Sprint 3 (2 de noviembre al 22 de noviembre). Al cierre de la semana 6, la totalidad de las historias del sprint 2 han sido integradas en `dev`. Gráfica en vivo: https://github.com/users/oscarsaraza/projects/5/insights/7
  - Captura de la semana 6:
<img width="920" height="auto" alt="Burndown chart sprint 3 - semana 6" src="https://github.com/user-attachments/assets/45800cae-4841-4c20-b279-8102ff17180a" />

- **Velocity chart:** puntos de historia planeados frente a terminados. Gráfica en vivo: https://github.com/users/oscarsaraza/projects/5/insights/4.
  - Captura de la semana 6:
<img width="920" height="auto" alt="Velocity chart" src="https://github.com/user-attachments/assets/5e9c522b-6f2c-414b-ae75-53fe3d352763" />

- **Value chart:** valor de negocio entregado por las historias terminadas: https://github.com/users/oscarsaraza/projects/5/insights/3.
  - Captura de la semana 6:
<img width="920" height="auto" alt="Gráfica de métrica de entrega de valor" src="https://github.com/user-attachments/assets/8f01bda8-5bcc-4c66-a57e-2607f938371a" />

- **Tablero del proyecto:** https://github.com/users/oscarsaraza/projects/5

- **Video de presentación de avances:** https://voicethread.com/myvoice/thread/34703236/198340875

### Sprint 3 · Semana 5

- **Parametrización de integración continua / despliegue continuo:** el proceso completo, con las etapas, las condiciones para fusionar y desplegar y sus evidencias, está en la página [Pipeline CI/CD](https://github.com/proyectos-miso/proyecto-final-miso/wiki/Pipeline-CI-CD). La infraestructura y los flujos continúan operando con la configuración establecida anteriormente: revisión obligatoria de PRs por al menos un integrante del grupo, análisis de SonarCloud, validación de políticas y gates SDD, aprobación manual obligatoria antes del despliegue a AWS y prueba de humo final.

- **Sprint Backlog y asignación por integrante:** historias del Sprint 3 asignadas a cada integrante en el tablero: https://github.com/users/oscarsaraza/projects/5
  - **HU-WEB-12** (Oscar): Rechazo claro por cuota contratada superada en Quote Edge con ventana de tiempo, cabecera `Retry-After` y telemetría `X-RateLimit-*`.
  - **HU-WEB-15** (Juan Camilo): Expediente, dictamen, liquidación de siniestros contra amparos y pago proporcional a beneficiarios con integración a S3.
  - **HU-MOV-08** (David): Captura de evidencia fotográfica del siniestro con ubicación precisa, hora certificada independiente y almacenamiento local cifrado.
  - **HU-MOV-09** (David): Encolado y envío resiliente de reportes de siniestro sin conexión.
  - **HU-MOV-10** (David): Radicado oficial y provisional por siniestro.
  - **HU-MOV-11** (Juan Camilo): Consulta del estado y línea de tiempo del siniestro en la app móvil.

<img width="1200" height="auto" alt="Tablero del Sprint 3" src="https://github.com/user-attachments/assets/16a618ab-b10a-4693-993d-df8d3b4466c5" />

- **Commits / pull requests:** https://github.com/proyectos-miso/proyecto-final-miso/pulls?q=is%3Apr. Commits en `dev`: https://github.com/proyectos-miso/proyecto-final-miso/commits/dev/. 
  Principales pull requests integrados y en revisión durante la semana:
  - **PR #257 (Docs):** Pendientes de rutas críticas para historias del Sprint 3 (fusionado a `dev`).
  - **PR #258 (Hotfix):** Endurecimiento de seguridad: solo el token de acceso abre la API y el TOTP sirve una sola vez (fusionado a `dev`).
  - **PR #259 (Docs):** Cierre y evidencias de HU-WEB-16 (fusionado a `dev`).
  - **PR #260 (Móvil):** HU-MOV-08 - Evidencia fotográfica del siniestro con ubicación y hora independiente (fusionado a `dev`).
  - **PR #261 (Web / Backend / Infra):** HU-WEB-15 - Dictamen y liquidación de siniestros, integración S3 y pagos a beneficiarios (fusionado a `dev`).
  - **PR #262 (Backend):** HU-WEB-12 - Rechazo claro al superar cuota contratada con ventana de tiempo y `Retry-After` (en revisión de pares con CI en verde).

- **Flujo de trabajo y estrategia de versionamiento:** https://github.com/proyectos-miso/proyecto-final-miso/network

- **Ejecución de pruebas:** cada ejecución del CI publica el resumen de pruebas de backend, web y móvil con sus reportes JUnit y de cobertura. Ejecuciones del CI: https://github.com/proyectos-miso/proyecto-final-miso/actions/workflows/ci.yml. 
Ejemplo de ejecución exitosa en `dev`: https://github.com/proyectos-miso/proyecto-final-miso/actions/runs/42532125842
  - **Backend:** 369 pruebas unitarias y de integración aprobadas (pytest, 99 % cobertura de líneas).
  - **Web:** 144 pruebas unitarias aprobadas en 24 suites (Vitest).
  - **Móvil:** 352 pruebas unitarias y de pantalla aprobadas (JUnit, Robolectric y Compose).

<img width="1200" height="auto" alt="imagen" src="https://github.com/user-attachments/assets/dea23930-fb05-4f4c-9bb8-86901dafb282" />

- **Peer review (opcional):** https://github.com/proyectos-miso/proyecto-final-miso/pulls?q=is%3Apr+review%3Aapproved

- **Revisión automática de código (opcional):** SonarCloud con el quality gate «Sonar way» en cada ejecución del CI: https://sonarcloud.io/project/overview?id=proyectos-miso_proyecto-final-miso&branch=main.

- **Burndown chart:** historias del Sprint 3 (2 de noviembre al 22 de noviembre). Al cierre de la semana 5, 2 de las historias principales (HU-MOV-08 y HU-WEB-15) ya están integradas en `dev`, 1 historia (HU-WEB-12) cuenta con implementación completa y PR abierto con CI en verde: https://github.com/users/oscarsaraza/projects/5/insights/7.

<img width="1200" height="auto" alt="Burndown chart sprint 3 - semana 5" src="https://github.com/user-attachments/assets/554a03f3-6d68-4503-a958-571e5311d250" />

- **Velocity chart:** puntos de historia planeados frente a terminados. Gráfica en vivo: https://github.com/users/oscarsaraza/projects/5/insights/4. Captura de la semana 5:

  ![Velocity chart](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/semana5/velocity-semana5.png)

- **Value chart:** valor de negocio entregado por las historias terminadas: https://github.com/users/oscarsaraza/projects/5/insights/3.

<img width="1200" height="auto" alt="imagen" src="https://github.com/user-attachments/assets/d09fcd8a-4ee0-45b0-9a37-12cab260624c" />

- **Tablero del proyecto:** https://github.com/users/oscarsaraza/projects/5

- **Video de presentación de avances:** https://voicethread.com/myvoice/thread/34676978/198156287

### Sprint 2 · Semana 4 (cierre del sprint)

- **Commits / pull requests:** las historias del Sprint 2 se integraron a `dev` mediante pull requests con revisión de otro integrante y el CI en verde, y pasaron a `main` con pull requests de `dev` a `main`. Pull requests: https://github.com/proyectos-miso/proyecto-final-miso/pulls?q=is%3Apr. Commits: https://github.com/proyectos-miso/proyecto-final-miso/commits/dev/

- **Flujo de trabajo y estrategia de versionamiento:** [GitFlow](GitFlow) y gráfica de red: https://github.com/proyectos-miso/proyecto-final-miso/network. Proceso de integración y despliegue: [Pipeline CI/CD](Pipeline-CI-CD). Versión del cierre del Sprint 2: [v0.3.0](https://github.com/proyectos-miso/proyecto-final-miso/releases/tag/v0.3.0)

- **Ejecución de pruebas:** cada ejecución del CI publica el resumen de pruebas de backend, web y móvil y guarda sus reportes JUnit; el despliegue a AWS termina con una prueba de humo en producción. Ejecuciones del CI: https://github.com/proyectos-miso/proyecto-final-miso/actions/workflows/ci.yml

  Resumen de pruebas al cierre del Sprint 2:

<img width="1200" height="auto" alt="pruebas" src="https://github.com/user-attachments/assets/168862eb-5784-41e8-8534-7f6f9f681991" />

  Prueba de humo en producción: https://github.com/proyectos-miso/proyecto-final-miso/actions/runs/40255500344

- **Peer review (opcional):** https://github.com/proyectos-miso/proyecto-final-miso/pulls?q=is%3Apr+is%3Amerged+review%3Aapproved

- **Revisión automática de código (opcional):** SonarCloud con el quality gate «Sonar way» en cada ejecución del CI: https://sonarcloud.io/project/overview?id=proyectos-miso_proyecto-final-miso&branch=dev

- **Burndown chart:** Sprint 2 (19 de octubre al 1 de noviembre)

<img width="1200" height="auto" alt="burn-down-sprint2" src="https://github.com/user-attachments/assets/672c63bf-4a24-4838-8739-b7c72cc4c5e4" />

- **Velocity chart:** puntos de historia planeados frente a terminados por sprint. Gráfica en vivo: https://github.com/users/oscarsaraza/projects/5/insights/4. Captura al cierre del Sprint 2

<img width="1200" height="auto" alt="velocidad" src="https://github.com/user-attachments/assets/c11917e6-0cb2-4927-b272-af9fe1d57843" />

- **Value chart:** valor de negocio entregado por las historias terminadas. Gráfica en vivo: https://github.com/users/oscarsaraza/projects/5/insights/3. Captura al cierre del Sprint 2:

<img width="1200" height="auto" alt="valor" src="https://github.com/user-attachments/assets/c088cae6-9d62-41a9-bebc-f1ba7832b4f8" />

- **Release burndown chart:** 

<img width="1200" height="auto" alt="release bd" src="https://github.com/user-attachments/assets/a1938a92-58fd-4b38-8097-79a46d452ac7" />

- **Code coverage chart:** porcentaje de líneas cubiertas por las pruebas de backend, web y móvil, analizado en SonarCloud con cada ejecución del CI: https://sonarcloud.io/project/activity?id=proyectos-miso_proyecto-final-miso&branch=dev&graph=coverage

  Resumen de cobertura al cierre del Sprint 2:

<img width="1200" height="auto" alt="cobertura" src="https://github.com/user-attachments/assets/fa60458c-f020-40dc-9796-45ab1cf3b21b" />

- **Retrospectiva:** qué salió bien, qué no salió bien y cómo mejorar en el Sprint 3:

1. Qué salió bien
Cumplimiento transversal y valor de negocio: Se completaron e integraron exitosamente las historias de usuario en las tres capas: canal B2B/Quote Edge (HU-WEB-10, HU-WEB-11, HU-WEB-14 con OAuth2, cuota atómica e idempotencia SHA-256), portal de gestión (HU-WEB-07, HU-WEB-08, HU-WEB-09, HU-WEB-16 con carátulas en S3 y protección de PII) y la app móvil sin conexión (HU-MOV-04 a HU-MOV-07 con base cifrada SQLCipher/Room, biometría y sincronización en segundo plano con WorkManager).
Consolidación del framework SDD y calidad continua: Adopción formal de Spec-Driven Development con gates de seguridad obligatorios, integración de SonarCloud y cobertura de pruebas automatizadas en CI para backend (Pytest), web (Vitest) y móvil (Kover).
Control de costos en infraestructura: Implementación del pipeline de destrucción bajo demanda en Terraform para apagar recursos (ECS, ALB, RDS, NAT) y reducir costos fijos a $0 USD fuera de horario.
Preparación anticipada del Sprint 3: Definición y entrega previa de los mockups visuales SVG (HU-MOV-08 a HU-MOV-11) para el módulo de radicación y seguimiento de siniestros.

2. Qué no salió bien
Concentración de fusiones al cierre del sprint: Múltiples ramas y PRs complejos (HU-WEB-08, HU-WEB-09, HU-MOV-07, HU-WEB-16) se cerraron e integraron de forma simultánea en las últimas jornadas, generando dependencias cruzadas entre ramas y alta carga de revisión en poco tiempo.
Fricciones en infraestructura que requirieron hotfixes: Se presentaron incidentes al desplegar desde cero en Terraform (VPC Origin de CloudFront, balanceadores internos y persistencia del estado remoto en S3) que exigieron ramas de hotfix urgentes durante el sprint.
Detección tardía de hallazgos de accesibilidad y maquetación: Ajustes de contraste (WCAG 2.2 AA), adaptación en pantallas de 320 px y sincronización del foco en TalkBack para Android se detectaron en etapas finales de revisión y no durante el desarrollo inicial.

3. Cómo mejorar en el Sprint 3
Integración continua más temprana y escalonada: Reducir el tamaño de los PRs y fusionar incrementos funcionales a dev a lo largo de las semanas, evitando cuellos de botella en los últimos días del ciclo.
Shift-left en accesibilidad y calidad de código: Correr validaciones locales de accesibilidad (axe/TalkBack) y reglas de SonarCloud antes de solicitar la revisión de pares, evitando correcciones reactivas.
Validación previa de infraestructura para siniestros: Probar los nuevos requerimientos de AWS (almacenamiento de evidencias y fotografías en S3) en ramas tempranas para que el despliegue de las historias de siniestro (HU-MOV-08 a HU-MOV-11) no sufra bloqueos de infraestructura.

- **Historias de usuario detalladas del Sprint 3:** cada historia con sus criterios de aceptación en formato Gherkin, sus requisitos no funcionales, su mockup y sus tareas. Listado completo: https://github.com/proyectos-miso/proyecto-final-miso/issues?q=is%3Aissue%20milestone%3A%22Sprint%203%22%20label%3Ahistoria-usuario
  - HU-WEB-12: https://github.com/proyectos-miso/proyecto-final-miso/issues/66
  - HU-WEB-15: https://github.com/proyectos-miso/proyecto-final-miso/issues/115
  - HU-MOV-08: https://github.com/proyectos-miso/proyecto-final-miso/issues/74
  - HU-MOV-09: https://github.com/proyectos-miso/proyecto-final-miso/issues/75
  - HU-MOV-10: https://github.com/proyectos-miso/proyecto-final-miso/issues/76
  - HU-MOV-11: https://github.com/proyectos-miso/proyecto-final-miso/issues/77

- **Tablero del proyecto:** Sprint 3 planeado y asignado por integrante: https://github.com/users/oscarsaraza/projects/5.

<img width="1200" height="auto" alt="Tablero Sprint 3" src="https://github.com/user-attachments/assets/3fb43e3a-5ed5-47a6-a402-a9a06812fc68" />

- **Video con evidencias incluida la funcionalidad:** [https://voicethread.com/myvoice/thread/34651484/197977761](https://voicethread.com/myvoice/thread/34651484/197977761)

### Sprint 2 · Semana 3

- **Parametrización de integración continua / despliegue continuo:** el proceso completo, con las etapas, las condiciones para fusionar y desplegar y sus evidencias, está en la página [Pipeline CI/CD](Pipeline-CI-CD). Esta semana se agregó el resumen de pruebas en cada ejecución, la aprobación obligatoria antes de desplegar en AWS y una prueba de humo al final del despliegue: https://github.com/proyectos-miso/proyecto-final-miso/pull/215

- **Ruleset configurado para las ramas main y dev**

  ![Rulesets](https://github.com/user-attachments/assets/d4d5b056-2510-48cf-a49d-40a98f0b00cc)

- **Solicitu de aprobación para despliegue a producción**

  ![Rulesets](https://github.com/user-attachments/assets/d54e9012-423c-4cc1-9399-afba2b5eca6c)

- **Ejecución de prueba de humo tras despliegue a producción**

  ![](https://github.com/user-attachments/assets/d800ad26-5375-40e7-b78c-b841ed32799d)

- **Sprint Backlog y asignación por integrante:** historias del Sprint 2 asignadas a cada integrante en el tablero: https://github.com/users/oscarsaraza/projects/5

  ![Tablero del Sprint 2](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/semana3/tablero-sprint2.png)

- **Commits / pull requests:** https://github.com/proyectos-miso/proyecto-final-miso/pulls?q=is%3Apr. Checks obligatorios en un pull request:

  ![Checks del pull request](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/semana3/pr-checks.png)

- **Flujo de trabajo y estrategia de versionamiento:** [GitFlow](GitFlow) y gráfica de red: https://github.com/proyectos-miso/proyecto-final-miso/network

- **Ejecución de pruebas:** cada ejecución del CI publica el resumen de pruebas de backend, web y móvil con sus reportes JUnit. Ejemplo: https://github.com/proyectos-miso/proyecto-final-miso/actions/runs/40169009550

  ![Resumen de pruebas del CI](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/semana3/ci-resumen-pruebas.png)

  Evidencias funcionales: casos de prueba ejecutados en el teléfono y en el portal, con su resultado, en el paquete de specs de cada historia:
  - HU-MOV-04: https://github.com/proyectos-miso/proyecto-final-miso/blob/dev/specs/HU-MOV-04-polizas-sin-conexion/test-cases.md
  - HU-MOV-05: https://github.com/proyectos-miso/proyecto-final-miso/blob/dev/specs/HU-MOV-05-copia-cifrada/test-cases.md
  - HU-MOV-06: https://github.com/proyectos-miso/proyecto-final-miso/blob/dev/specs/HU-MOV-06-ultima-sincronizacion/test-cases.md
  - HU-MOV-07: https://github.com/proyectos-miso/proyecto-final-miso/blob/feature/HU-MOV-07-sincronizacion-automatica/specs/HU-MOV-07-sincronizacion-automatica/test-cases.md
  - HU-WEB-07: https://github.com/proyectos-miso/proyecto-final-miso/blob/dev/specs/HU-WEB-07-motivo-de-rechazo/test-cases.md

- **Peer review (opcional):** https://github.com/proyectos-miso/proyecto-final-miso/pulls?q=is%3Apr+review%3Aapproved

- **Revisión automática de código (opcional):** SonarCloud con el quality gate «Sonar way» en cada ejecución del CI: https://sonarcloud.io/project/overview?id=proyectos-miso_proyecto-final-miso&branch=dev

  ![Quality gate en SonarCloud](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/semana3/sonarcloud-quality-gate.png)

- **Burndown chart:** historias abiertas del Sprint 2 (19 de octubre al 1 de noviembre). Al cierre de la semana 3 las 11 historias siguen abiertas: 7 ya están integradas en `dev` y 1 en revisión; la línea baja cuando se cierran. Gráfica en vivo: https://github.com/users/oscarsaraza/projects/5/insights/1. Captura:

  ![Burndown chart](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/semana3/burndown-semana3.png)

- **Velocity chart:** gráfica en vivo: https://github.com/users/oscarsaraza/projects/5/insights/4. Captura de la semana 3:

  ![Velocity chart](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/semana3/velocity-semana3.png)

- **Value chart:** gráfica en vivo: https://github.com/users/oscarsaraza/projects/5/insights/3. Captura de la semana 3:

  ![Value chart](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/semana3/value-semana3.png)

- **Tablero del proyecto:** https://github.com/users/oscarsaraza/projects/5

- **Video con evidencias:** [https://voicethread.com/myvoice/thread/34624088/197779645](https://voicethread.com/myvoice/thread/34624088/197779645)

### Sprint 1 · Semana 2 (cierre del sprint)

- **Commits / pull requests:** los cambios del Sprint 1 se integraron a la rama "dev" mediante pull requests; los commits pueden apreciarse en el siguiente enlace: https://github.com/proyectos-miso/proyecto-final-miso/commits/dev/
- **Flujo de trabajo y estrategia de versionamiento:** la gráfica de red de git permite evidenciar la adopción de Gitflow: https://github.com/proyectos-miso/proyecto-final-miso/network. Las decisiones, el diagrama y las reglas del flujo están documentados en la wiki: https://github.com/proyectos-miso/proyecto-final-miso/wiki/GitFlow. Versión del cierre del Sprint 1, publicada como release `v0.2.0`: https://github.com/proyectos-miso/proyecto-final-miso/releases/tag/v0.2.0
- **Ejecución de pruebas:** evidencia de la ejecución de las pruebas automatizadas con cada commit cargado al repositorio: https://github.com/proyectos-miso/proyecto-final-miso/actions/workflows/ci.yml
- **Peer review (opcional):** los pull requests son revisados y aprobados por otro integrante del grupo antes de integrarse: https://github.com/proyectos-miso/proyecto-final-miso/pulls?q=is%3Apr+is%3Amerged+review%3Aapproved
- **Revisión automática de código (opcional):** SonarCloud analiza la calidad y la cobertura del código en cada ejecución del CI, con el quality gate «Sonar way»: https://sonarcloud.io/project/overview?id=proyectos-miso_proyecto-final-miso&branch=dev
- **Burndown chart:** trabajo pendiente del Sprint 1 (puntos de historia) frente a los días del sprint. Gráfica en vivo: https://github.com/users/oscarsaraza/projects/5/insights/1. Captura al cierre del Sprint 1 (18 de octubre de 2026):

  ![Burndown chart del Sprint 1](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/sprint1/burndown-sprint1.png)

- **Velocity chart:** puntos de historia planeados frente a terminados por sprint. Gráfica en vivo: https://github.com/users/oscarsaraza/projects/5/insights/4. Captura al cierre del Sprint 1:

  ![Velocity chart del Sprint 1](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/sprint1/velocity-sprint1.png)

- **Value chart:** valor de negocio entregado por las historias terminadas. Gráfica en vivo: https://github.com/users/oscarsaraza/projects/5/insights/3. Captura al cierre del Sprint 1:

  ![Value chart del Sprint 1](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/sprint1/value-sprint1.png)

- **Release burndown chart:** puntos de historia pendientes del proyecto al cierre de cada sprint (63 puntos en 28 historias), planeado frente a real:

  ![Release burndown chart](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/sprint1/release-burndown-sprint1.png)

- **Code coverage chart:** porcentaje de líneas de código cubiertas por las pruebas automatizadas de backend, web y móvil, analizado en SonarCloud con cada ejecución del CI. Proyecto en SonarCloud: https://sonarcloud.io/project/overview?id=proyectos-miso_proyecto-final-miso&branch=dev. Resumen de cobertura y calidad al cierre del Sprint 1:

  ![Resumen de cobertura en SonarCloud](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/sprint1/coverage-resumen-sprint1.png)

  Evolución de la cobertura en el tiempo:

  ![Gráfica de cobertura en SonarCloud](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/sprint1/coverage-grafica-sprint1.png)

- **Retrospectiva:** qué salió bien, qué no salió bien y cómo mejorar en el Sprint 2, consolidado por el equipo: https://github.com/proyectos-miso/proyecto-final-miso/wiki/Retrospectiva-Sprint-1. Versión en PDF: https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/Retrospectiva-Sprint1.pdf
- **Historias de usuario detalladas del Sprint 2:** cada historia incluye sus criterios de aceptación en formato Gherkin, los requisitos no funcionales asociados, su mockup en el prototipo y su descomposición en tareas. Listado completo: https://github.com/proyectos-miso/proyecto-final-miso/issues?q=is%3Aissue%20milestone%3A%22Sprint%202%22%20label%3Ahistoria-usuario
  - HU-WEB-07: https://github.com/proyectos-miso/proyecto-final-miso/issues/61
  - HU-WEB-08: https://github.com/proyectos-miso/proyecto-final-miso/issues/62
  - HU-WEB-09: https://github.com/proyectos-miso/proyecto-final-miso/issues/63
  - HU-WEB-10: https://github.com/proyectos-miso/proyecto-final-miso/issues/64
  - HU-WEB-11: https://github.com/proyectos-miso/proyecto-final-miso/issues/65
  - HU-WEB-14: https://github.com/proyectos-miso/proyecto-final-miso/issues/113
  - HU-WEB-16: https://github.com/proyectos-miso/proyecto-final-miso/issues/114
  - HU-MOV-04: https://github.com/proyectos-miso/proyecto-final-miso/issues/70
  - HU-MOV-05: https://github.com/proyectos-miso/proyecto-final-miso/issues/71
  - HU-MOV-06: https://github.com/proyectos-miso/proyecto-final-miso/issues/72
  - HU-MOV-07: https://github.com/proyectos-miso/proyecto-final-miso/issues/73
- **Tablero del proyecto:** https://github.com/users/oscarsaraza/projects/5
- **Video con evidencias incluida la funcionalidad:** https://voicethread.com/myvoice/thread/34571603/197587066

### Sprint 1 · Semana 1

- **Parametrización de integración continua / despliegue continuo:** parte del trabajo de esta semana, aparte de la implementación de historias de usuario, consistió en la configuración de los flujos de trabajo de CI/CD. El siguiente enlace permite evidenciar la configuración y la ejecución satisfactoria del despliegue automatizado de la rama "main" a AWS: https://github.com/proyectos-miso/proyecto-final-miso/actions/workflows/deploy.yml. Este otro enlace corresponde al despliegue en producción: https://d2sggiztlzw8ab.cloudfront.net
- **Sprint Backlog y asignación por integrante:** el tablero del sprint actual muestra las historias de usuario asignadas para el sprint, su asignación a cada uno de los integrantes del grupo y su estado de ejecución: https://github.com/users/oscarsaraza/projects/5
- **Commits / pull requests:** por tratarse de un avance parcial de la ejecución del Sprint 1, los cambios se han integrado a la rama "dev"; los commits pueden apreciarse en el siguiente enlace: https://github.com/proyectos-miso/proyecto-final-miso/commits/dev/
- **Flujo de trabajo y estrategia de versionamiento:** la gráfica de red de git permite evidenciar la decisión del grupo de adoptar Gitflow: https://github.com/proyectos-miso/proyecto-final-miso/network. Las decisiones, el diagrama y las reglas del flujo están documentados en la wiki: https://github.com/proyectos-miso/proyecto-final-miso/wiki/GitFlow
- **Ejecución de pruebas:** esta es la evidencia de la ejecución de las pruebas automatizadas de código con cada commit cargado al repositorio: https://github.com/proyectos-miso/proyecto-final-miso/actions/workflows/ci.yml
- **Peer review (opcional):** los pull requests son revisados y aprobados por otro integrante del grupo antes de integrarse: https://github.com/proyectos-miso/proyecto-final-miso/pulls?q=is%3Apr+is%3Amerged+review%3Aapproved
- **Burndown chart:** https://github.com/users/oscarsaraza/projects/5/insights/1
- **Velocity chart:** https://github.com/users/oscarsaraza/projects/5/insights/4
- **Value chart:** https://github.com/users/oscarsaraza/projects/5/insights/3
- **Tablero del proyecto:** https://github.com/users/oscarsaraza/projects/5
- **Video con evidencias:** https://voicethread.com/myvoice/thread/34544283

## Proyecto Final 1

[Ver entregables del Proyecto Final 1](Proyecto-Final-1)

## Integrantes

| Integrante       | Rol principal                                         | Rol secundario                     |
| ---------------- | ----------------------------------------------------- | ---------------------------------- |
| Oscar Saraza     | Gerente del proyecto / Líder DevOps e Infraestructura | Backend y coordinación de entregas |
| David Gutiérrez  | Arquitecto de software / Líder Backend y Datos        | QA y Performance                   |
| Juan Camilo Peña | Líder de Clientes Web y Móvil                         | UX, experimentación y evidencias   |
