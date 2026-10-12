# Proyecto Solventa

## Equipo 7

Solventa es una propuesta de aseguradora digital basada en servicios en la nube, Open Finance y Open Data. El proyecto contempla aplicaciones web y móvil, considerando atributos de calidad como seguridad, disponibilidad, escalabilidad, latencia, facilidad de modificación y facilidad de integración.

## Proyecto Final 2

### Sprint 1 · Semana 1

- **Parametrización de integración continua / despliegue continuo:** parte del trabajo de esta semana, aparte de la implementación de historias de usuario, consistió en la configuración de los flujos de trabajo de CI/CD. El siguiente enlace permite evidenciar la configuración y ejecución satisfactoria del despliegue automatizado de la rama "main" a AWS: https://github.com/oscarsaraza/proyecto-final-miso/actions/workflows/deploy.yml. Este otro enlace corresponde al despliegue en producción: https://d2sggiztlzw8ab.cloudfront.net
- **Sprint Backlog y asignación por integrante:** el tablero del sprint actual muestra las historias de usuario asignadas para el sprint, su asignación a cada uno de los integrantes del grupo, su estado de ejecución y las tareas en que se divide cada historia: https://github.com/users/oscarsaraza/projects/5
- **Commits / pull requests:** por tratarse de un avance parcial de la ejecución del sprint 1, los cambios han sido integrados a la rama "dev", commits que pueden apreciarse en el siguiente enlace: https://github.com/oscarsaraza/proyecto-final-miso/commits/dev/. Cada historia se integró mediante un pull request: https://github.com/oscarsaraza/proyecto-final-miso/pulls?q=is%3Apr+is%3Amerged
- **Flujo de trabajo y estrategia de versionamiento:** el grupo adoptó gitflow: cada historia se desarrolla en una rama "feature", se integra a "dev" mediante pull request y "dev" se integra a "main" para desplegar. Los commits siguen la convención Conventional Commits y los cambios se registran en el CHANGELOG. La gráfica de red de git permite evidenciarlo: https://github.com/oscarsaraza/proyecto-final-miso/network
- **Ejecución de pruebas:** esta es la evidencia de la ejecución de las pruebas automatizadas de código con cada commit cargado al repositorio: https://github.com/oscarsaraza/proyecto-final-miso/actions/workflows/ci.yml. Las pruebas manuales siguen esta guía: https://github.com/oscarsaraza/proyecto-final-miso/blob/dev/docs/GUIA-PRUEBAS-SPRINT1.md
- **Peer review (opcional):** los pull requests son revisados y aprobados por otro integrante del grupo antes de integrarse: https://github.com/oscarsaraza/proyecto-final-miso/pulls?q=is%3Apr+is%3Amerged+review%3Aapproved
- **Burndown chart:** https://github.com/users/oscarsaraza/projects/5/insights/1
- **Velocity chart:** https://github.com/users/oscarsaraza/projects/5/insights/4
- **Value chart:** https://github.com/users/oscarsaraza/projects/5/insights/3
- **Tablero del Proyecto:** https://github.com/users/oscarsaraza/projects/5
- **Video con evidencias:** _pendiente_

## Proyecto Final 1

[Ver entregables del Proyecto Final 1](Proyecto-Final-1)

## Integrantes

| Integrante       | Rol principal                                         | Rol secundario                     |
| ---------------- | ----------------------------------------------------- | ---------------------------------- |
| Oscar Saraza     | Gerente del proyecto / Líder DevOps e Infraestructura | Backend y coordinación de entregas |
| David Gutiérrez  | Arquitecto de software / Líder Backend y Datos        | QA y Performance                   |
| Juan Camilo Peña | Líder de Clientes Web y Móvil                         | UX, experimentación y evidencias   |
