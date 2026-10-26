# Pipeline CI/CD

Plataforma y herramientas: **GitHub** (repositorio, pull requests, Actions y Projects), **SonarCloud** (revisión automática de código) y **AWS** (Terraform, ECR, ECS Fargate, RDS, S3 y CloudFront). El detalle completo del proceso está en el repositorio: [`docs/ci-cd.md`](https://github.com/proyectos-miso/proyecto-final-miso/blob/dev/docs/ci-cd.md).

## Recorrido de un cambio

```mermaid
flowchart LR
    A["Rama feature/HU-… o hotfix/…"] -->|push| B["CI en la rama"]
    B --> C["Pull request hacia dev"]
    C -->|"CI en verde, SonarCloud y SDD gate, 1 revisión"| D["dev"]
    D --> E["Pull request dev → main"]
    E -->|"CI en verde y 1 revisión"| F["main"]
    F --> G{"Aprobación del ambiente produccion"}
    G -->|aprobado| H["Terraform"]
    H --> I["Backend en ECS"]
    H --> J["Portal en S3 y CloudFront"]
    I --> K["Prueba de humo"]
    J --> K
    K --> L["Etiqueta y release vX.Y.Z"]
```

## Integración continua: qué se verifica en cada cambio

| Etapa | Qué verifica | Evidencia |
|---|---|---|
| Backend | Pruebas unitarias y de integración con pytest contra PostgreSQL 16 | Resumen de pruebas y reporte JUnit en cada ejecución |
| Web | Pruebas con Vitest y compilación de producción del portal | Resumen de pruebas y reporte JUnit |
| Móvil | Pruebas unitarias, de pantallas (Robolectric y Compose) y del cliente HTTP | Resumen de pruebas y reporte JUnit |
| Terraform | Formato y validez de la infraestructura | Resultado en la ejecución |
| SonarCloud | Quality gate «Sonar way»: cobertura del código nuevo ≥ 80 %, sin vulnerabilidades, duplicación ≤ 3 % | Análisis por rama y por pull request |
| SDD gate | Paquetes de spec, secretos, rutas críticas y dependencias | Resultado en la ejecución |

## Condiciones para fusionar y desplegar

- A `dev` y `main` solo se llega por pull request, con todas las etapas en verde y la aprobación de otro integrante.
- El despliegue a producción solo sale de `main`, espera la aprobación de un revisor del ambiente `produccion` y termina con una prueba de humo sobre el portal, la salud del backend y la API.
- Entre entregas la infraestructura se apaga con el flujo de destrucción, que pide confirmación, y se recrea con el mismo despliegue aprobado.

## Evidencias

- Resumen de pruebas por componente en una ejecución del CI (backend 190, web 91 y móvil 121 pruebas aprobadas), en la pestaña Summary: https://github.com/proyectos-miso/proyecto-final-miso/actions/runs/40169009550
- Pull request que agregó el resumen de pruebas, la aprobación del despliegue y la prueba de humo: https://github.com/proyectos-miso/proyecto-final-miso/pull/215
- Ejecuciones del CI: https://github.com/proyectos-miso/proyecto-final-miso/actions/workflows/ci.yml
- Despliegue a AWS: https://github.com/proyectos-miso/proyecto-final-miso/actions/workflows/deploy.yml
- Apagado de la infraestructura: https://github.com/proyectos-miso/proyecto-final-miso/actions/workflows/destroy.yml
- Calidad y cobertura en SonarCloud: https://sonarcloud.io/project/overview?id=proyectos-miso_proyecto-final-miso&branch=dev
- Flujo de ramas y versiones: [GitFlow](GitFlow)

## Despliegue controlado en AWS

- **Aprobación del ambiente produccion:**

  ![Aprobación del despliegue](https://github.com/user-attachments/assets/d54e9012-423c-4cc1-9399-afba2b5eca6c)

- **Prueba de humo en producción:**

  ![Prueba de humo](https://github.com/user-attachments/assets/d800ad26-5375-40e7-b78c-b841ed32799d)

- **Ramas protegidas:**

  ![Ruleset de dev y main](https://github.com/user-attachments/assets/d4d5b056-2510-48cf-a49d-40a98f0b00cc)

- **Ejecución del 25 de octubre:** aprobación, despliegue y prueba de humo en verde: https://github.com/proyectos-miso/proyecto-final-miso/actions/runs/40255500344
