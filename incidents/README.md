# Días de incidencia

Cada incidente de laboratorio se abre como un Issue en este repo con:

- Título: `[Día N] <síntoma corto>`
- Labels: `incidente`, y `resuelto` al cerrarlo
- Cuerpo: fecha, síntoma, comandos de diagnóstico, causa raíz, fix y link al postmortem y a la evidencia

Después se escribe el postmortem usando `templates/postmortem-template.md` y se cierra el Issue pegando el link.

Nunca incluyas credenciales, tokens, claves privadas ni datos reales en el Issue ni en las capturas.
