# Registro de ejecución

> Completa esta tabla después de ejecutar la colección. Mientras esté vacía, el proyecto no afirma ningún resultado.

- **Fecha y hora:**
- **Herramienta y versión (Postman / Newman):**
- **URL base:** https://dummyjson.com
- **Contexto de red:**
- **Resumen:** ___ solicitudes, ___ aserciones aprobadas, ___ fallidas

| Caso | Solicitud | Resultado (Aprobado / Fallido / Bloqueado) | Reintento | Notas o BUG-XXX |
|---|---|---|---|---|
| TC-001 | Productos — primera página | | | |
| TC-002 | Producto — identificador existente | | | |
| TC-003 | Productos — búsqueda por teléfono | | | |
| TC-004 | Producto — identificador inexistente | | | |
| TC-005 | Productos — primera página (ids) | | | |
| TC-006 | Productos — limit=0 | | | |
| TC-007 | Productos — skip fuera de rango | | | |
| TC-008 | Productos — búsqueda sin coincidencias | | | |
| TC-009 | Producto — identificador no numérico | | | |

## Cómo guardar evidencia
`newman run postman/coleccion-pruebas-api-tienda.json --reporters cli,json --reporter-json-export evidencia/resultado.json`
