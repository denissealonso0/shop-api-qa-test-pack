# Plan de pruebas — Pruebas de API de tienda

## Objetivo

Comprobar que la API de demostración devuelve datos de productos utilizables al listarlos, buscarlos y consultar su detalle, y que responde con “no encontrado” ante un identificador inexistente.

## Alcance

- `GET /products`: listado y metadatos de paginación.
- `GET /products/1`: detalle de un producto.
- `GET /products/search?q=phone`: la búsqueda devuelve una colección de resultados.
- `GET /products/999999`: comportamiento ante un identificador inexistente.

### Exclusiones

Autenticación, operaciones de creación, actualización o eliminación, interfaz, pagos, seguridad, carga, compatibilidad y persistencia de datos. El objetivo es un servicio de demostración, no un acuerdo de servicio de producción.

## Riesgos y prioridades

| Riesgo | Impacto | Cobertura |
|---|---|---|
| Falla el listado de productos | Alto: no se puede explorar el catálogo | Campos obligatorios, tipo de arreglo y metadatos de paginación |
| La respuesta del detalle está incompleta | Alto: no se puede mostrar la página del producto | Campos obligatorios y tipos de valores |
| La búsqueda devuelve datos mal formados | Medio: dificulta encontrar productos | Arreglo de resultados y estructura de producto |
| Se maneja mal un identificador inexistente | Medio: respuesta de error deficiente | Respuesta 404 y mensaje de error |
| Cambia la API pública de demostración | Medio: falsas alarmas o supuestos desactualizados | Registrar fecha y evidencia de la respuesta |

## Enfoque

Ejecuta la colección de Postman proporcionada contra la URL pública documentada. Las aserciones comprueban propiedades estables del contrato y códigos de estado, no valores variables del catálogo. Registra la fecha real, la cantidad de pruebas aprobadas y fallidas, y cualquier fallo. Si una solicitud falla, repítela una vez para distinguir un problema transitorio de red o del servicio de un error reproducible del producto.

## Criterios de entrada y salida

**Entrada:** servicio accesible; colección importada; no se requieren credenciales.

**Salida:** cada solicitud incluida en el alcance tiene un resultado registrado; cada fallo confirmado cuenta con un reporte reproducible y evidencia de solicitud y respuesta sin datos sensibles; cualquier problema de disponibilidad que siga sin resolverse queda registrado por separado.

## Entregables

Plan de pruebas, casos en CSV, colección de Postman y plantilla de reporte de errores. La existencia de estos materiales no implica que se hayan ejecutado las pruebas.
