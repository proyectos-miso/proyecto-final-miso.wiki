**Equipo 7**  
**Sprint 3:** 2 al 22 de noviembre de 2026  
**Participantes:** Oscar Rafael Saraza Briceño · David Gutiérrez · Juan Camilo Peña Perdomo

## Resultado del sprint

- Las **6 historias** planeadas quedaron terminadas: 14 puntos y valor 24. El burndown llegó a cero el 15 de noviembre, una semana antes del cierre.
- Con esto el proyecto completa **28 historias y 63 puntos** en tres sprints.
- El CI terminó en verde: 793 pruebas de backend, 222 de web y 644 de móvil. La cobertura quedó en 90,1 % en SonarCloud.

## Seguimiento de lo acordado en el Sprint 2

| Acción acordada | Resultado |
|---|---|
| Integrar a `dev` de forma escalonada, no al final | Se cumplió: las historias se integraron en dos tandas (8 y 15 de noviembre) y no en los últimos días |
| Probar antes la infraestructura de siniestros (fotos en S3) | Se cumplió en lo funcional: las fotos y documentos se guardan y se verifican sin bloqueos. Pero el despliegue volvió a necesitar hotfixes (bloqueo del estado de Terraform en DynamoDB) |
| Revisar accesibilidad y calidad antes de pedir revisión | Parcial: las pruebas con lector de pantalla de HU-WEB-08 y HU-WEB-09 quedaron pendientes después de integrar |

## ¿Qué salió bien?

- **El flujo completo de siniestros funciona de punta a punta.** El asegurado reporta con fotos que guardan ubicación y hora, el analista verifica su integridad, dictamina y ordena el pago, y el asegurado ve el estado y el motivo en la app.
- **Reportar sin señal es confiable.** El reporte queda cifrado en cola y se envía solo al volver la conexión, y el radicado provisional se reemplaza por el oficial sin que el asegurado repita nada.
- **Terminamos antes del cierre.** Eso dejó tiempo para la documentación técnica y un manual de usuario con más de cien capturas del producto real.
- **El CI con resumen de pruebas, SonarCloud y el gate SDD** se mantuvo estable durante todo el sprint.

## ¿Qué no salió bien?

- **La infraestructura siguió necesitando hotfixes** al desplegar desde cero, ahora por el bloqueo del estado de Terraform.
- **La cobertura bajó de 94,2 % a 90,1 %.** El código creció de unas 5.300 a 15.030 líneas por cubrir y las pruebas no crecieron al mismo ritmo en todo.
- **Al recorrer la app para el manual apareció un error:** la billetera seguía mostrando «Ver el reporte en cola de envío» después de que el reporte ya se había enviado, hasta reiniciar la app.

## ¿Qué aprendimos?

- Diseñar los mockups como flujos desde el principio y validar el prototipo contra los criterios de aceptación antes de empezar a programar.
- Cerrar la spec, incluidas las pruebas manuales, como parte del Definition of Done antes de pedir el merge, no después.
- Probar cada cambio de infraestructura con `terraform test` y con un despliegue desde cero antes de llevarlo a `main`.
- Hacer un recorrido de punta a punta del producto antes de cerrar el sprint: encuentra errores que las pruebas unitarias no ven.
