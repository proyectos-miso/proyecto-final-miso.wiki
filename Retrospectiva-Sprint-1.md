[← Volver al inicio](Home) · [Descargar en PDF](https://raw.githubusercontent.com/wiki/proyectos-miso/proyecto-final-miso/entregas/Retrospectiva-Sprint1.pdf)

**Equipo 7**  
**Sprint 1:** 5 al 18 de octubre de 2026  
**Participantes:** Oscar Rafael Saraza Briceño · David Gutiérrez · Juan Camilo Peña Perdomo

---

## Resultado del sprint

| Indicador | Valor |
|---|---|
| Historias planeadas | 11 historias · 24 puntos |
| Historias terminadas al cierre | 11 historias · 24 puntos |
| Pull requests | 13, de los tres integrantes (#133 a #137, #138, #150, #155, #160, #161, #162, #164 y #201) |
| Commits en `dev` durante el sprint | 59 |
| Ejecuciones del CI | 77, todas exitosas salvo una cancelada |
| Despliegues a AWS desde `main` | 5, de los cuales 4 exitosos |

## ¿Qué salió bien?

1. **Integración continua desde el primer día.** El CI ejecutó las pruebas de backend, web, móvil y Terraform en cada commit y pull request: 77 ejecuciones durante el sprint, sin fallas al integrar en `dev`.
2. **Despliegue continuo funcionando.** Después de corregir la configuración inicial, `main` se despliega automáticamente en AWS y el portal quedó publicado en producción.
3. **Trabajo distribuido y visible.** Cada historia tuvo un responsable y se descompuso en tareas en el tablero; los tres integrantes aportaron commits y pull requests de forma equilibrada.
4. **Flujo de ramas claro.** Cada historia se desarrolló en su rama `feature` y se integró a `dev` por pull request, con la estrategia documentada en la wiki (GitFlow).
5. **Revisión entre pares.** Los pull requests de mayor tamaño se revisaron y aprobaron por otro integrante, lo que permitió detectar problemas de seguridad y de calidad antes de integrar.
6. **Pruebas automatizadas por historia.** Las historias se acompañaron de sus casos de prueba (`TC-S1-*`), con cobertura del backend de 93.6 % de las líneas.

## ¿Qué no salió bien?

1. **Dependencias entre historias.** Varias historias web (HU-WEB-01 a HU-WEB-06) modificaban el mismo flujo del cotizador, lo que obligó a coordinar el orden de integración y a resolver ajustes entre ramas.
2. **Estimaciones ajustadas.** Algunas historias requirieron más trabajo del previsto; por ejemplo, el acceso alternativo de la app móvil (HU-MOV-02) necesitó construir también el login del asegurado en el backend.
3. **Preparación del entorno local.** Configurar el entorno de cada integrante (Android SDK, emulador con huella, dependencias de backend y web) tomó más tiempo del esperado al inicio del sprint.
4. **Convenciones aplicadas a medias al comienzo.** Algunas ramas no siguieron la convención de nombres (`hu-web-13`, `devv/david`); se corrigió al documentar el flujo de trabajo y sus reglas en la wiki ([GitFlow](https://github.com/proyectos-miso/proyecto-final-miso/wiki/GitFlow)).

## ¿Cómo mejorar en el Sprint 2?

| Acción | Responsable | Cuándo |
|---|---|---|
| Activar protección de ramas en `dev` y `main`: solo pull requests con CI en verde y una aprobación | Oscar | Inicio del Sprint 2 |
| Integrar pull requests pequeños, uno por historia, a lo largo del sprint y no al final | Todo el equipo | Durante el Sprint 2 |
| Medir y publicar la cobertura de backend, web y móvil en cada ejecución del CI y en SonarCloud (PR #201) | Juan Camilo (CI) y Oscar (SonarCloud) | Primera semana del Sprint 2 |
