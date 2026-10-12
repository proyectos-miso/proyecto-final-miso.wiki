# GitFlow

[← Volver al inicio](Home)

## Decisión

El equipo adoptó **GitFlow** como flujo de trabajo y estrategia de versionamiento para el Proyecto Final 2, por tres razones:

1. **`main` siempre desplegable:** el despliegue continuo publica en AWS cada cambio que llega a `main`, así que solo debe recibir código integrado y probado.
2. **Integración continua en `dev`:** las historias de los tres integrantes se juntan en `dev` durante el sprint, sin afectar producción.
3. **Trazabilidad:** cada historia de usuario tiene su propia rama y su propio pull request, lo que permite seguir el trabajo desde el tablero hasta el código y ver los aportes de cada integrante.

## Diagrama

```mermaid
gitGraph
    commit id: "Estructura inicial"
    branch dev
    checkout dev
    commit id: "Configuración CI/CD"
    branch feature/HU-MOV-01-biometria
    checkout feature/HU-MOV-01-biometria
    commit id: "feat(movil): BiometricPrompt"
    commit id: "test(movil): TC-S1-09"
    checkout dev
    branch feature/HU-WEB-03-desglose-prima
    checkout feature/HU-WEB-03-desglose-prima
    commit id: "feat(backend): motor de tarifa"
    commit id: "feat(web): desglose"
    checkout dev
    merge feature/HU-WEB-03-desglose-prima id: "PR #137"
    merge feature/HU-MOV-01-biometria id: "PR #133"
    checkout main
    merge dev id: "Cierre Sprint 1" tag: "v0.2.0"
    checkout dev
    commit id: "Sprint 2"
```

## Ramas

| Rama | Propósito | Se crea desde | Se integra a |
|---|---|---|---|
| `main` | Código en producción; cada cambio se despliega automáticamente en AWS | — | — |
| `dev` | Integración del trabajo del sprint | `main` | `main`, al cerrar cada sprint |
| `feature/HU-<COMPONENTE>-<NN>-<descripcion>` | Desarrollo de una historia de usuario | `dev` | `dev`, mediante pull request |
| `hotfix/<descripcion>` | Corrección urgente de un error en producción | `main` | `main` y `dev` |

Ejemplos de ramas `feature`: `feature/HU-MOV-01-biometria`, `feature/HU-WEB-03-desglose-prima`.

## Reglas

**Ramas**
1. Cada historia de usuario se desarrolla en su propia rama `feature`, creada desde `dev` y nombrada con el identificador de la historia y una descripción corta en minúsculas separada por guiones.
2. Nadie hace commits directos en `main` ni en `dev`; todo cambio entra por pull request.
3. Si `dev` avanza mientras se trabaja en una historia, se integra `dev` en la rama `feature` antes de abrir el pull request.

**Commits**

4. Los mensajes siguen la convención [Conventional Commits](https://www.conventionalcommits.org/es/v1.0.0/): `tipo(alcance): descripción`. Tipos usados: `feat`, `fix`, `docs`, `test`, `refactor`, `chore`, `ci`. Ejemplo: `feat(movil): integrar BiometricPrompt con biometria fuerte`.
5. Cada commit referencia la tarea o la historia en el cuerpo del mensaje, por ejemplo `Refs #117, #67`.

**Pull requests**

6. El título del pull request sigue la misma convención de los commits, y la descripción indica la historia, los cambios, las pruebas realizadas y las tareas que cierra (`Closes #n`).
7. Un pull request se integra solo si las pruebas del CI están en verde y otro integrante del equipo lo revisó y aprobó.
8. Se integra con *merge commit*, sin *squash*, para conservar los commits de cada integrante. Después se borra la rama `feature`.

**Versionamiento**

9. Al cerrar cada sprint, `dev` se integra a `main` mediante un pull request y se marca una versión con [versionado semántico](https://semver.org/lang/es/) (`vMAYOR.MENOR.PARCHE`), por ejemplo `v0.2.0` al cerrar el Sprint 1.
10. Los cambios de cada versión se registran en el `CHANGELOG.md`, siguiendo el formato [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/).

## Evidencias

- Gráfica de red de ramas: https://github.com/oscarsaraza/proyecto-final-miso/network
- Pull requests del proyecto: https://github.com/oscarsaraza/proyecto-final-miso/pulls?q=is%3Apr
- Registro de cambios: https://github.com/oscarsaraza/proyecto-final-miso/blob/dev/CHANGELOG.md
