# Registro de ejecución

> Resultados tomados de la pantalla de resultados del Collection Runner de Postman (capturas del autor).

- **Fecha y hora:** 2026-11-29, 20:47:14 (hora local)
- **Herramienta y versión (Postman / Newman):** Collection Runner de la app de Postman (versión no registrada); 1 iteración, sin entorno
- **URL base:** https://dummyjson.com
- **Contexto de red:** conexión doméstica, sin proxy conocido (no registrado)
- **Resumen:** 8 solicitudes, 19 aserciones aprobadas, 0 fallidas, 0 omitidas, 0 errores; duración 3 s 625 ms; tiempo promedio de respuesta 354 ms

| Caso | Solicitud | Resultado (Aprobado / Fallido / Bloqueado) | Reintento | Notas o BUG-XXX |
|---|---|---|---|---|
| TC-001 | Productos — primera página | Aprobado (4/4) | | |
| TC-002 | Producto — identificador existente | Aprobado (2/2) | | |
| TC-003 | Productos — búsqueda por teléfono | Aprobado (4/4) | | |
| TC-004 | Producto — identificador inexistente | Aprobado (2/2), HTTP 404 | | |
| TC-005 | Productos — primera página (ids) | Aprobado (1/1, dentro de la primera solicitud) | | |
| TC-006 | Productos — limit=0 | Aprobado (2/2) | | |
| TC-007 | Productos — skip fuera de rango | Aprobado (2/2) | | |
| TC-008 | Productos — búsqueda sin coincidencias | Aprobado (2/2) | | |
| TC-009 | Producto — identificador no numérico | Aprobado (1/1), el servicio respondió HTTP 404 | | |

## Cómo guardar evidencia
`newman run postman/coleccion-pruebas-api-tienda.json --reporters cli,json --reporter-json-export evidencia/resultado.json`


## Observaciones
- No se confirmó ningún error del producto, así que no se abrió ningún reporte (BUG-XXX).
- No hubo reintentos porque no hubo fallos.
- TC-009: el contrato de un id no numérico no está documentado; se registró que DummyJSON respondió 404 y la aserción solo exige un código 4xx.
- Una sola ejecución no demuestra estabilidad; conviene repetirla en otro momento.
