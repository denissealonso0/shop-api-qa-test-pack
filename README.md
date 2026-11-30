# Proyecto de portafolio QA: pruebas de API de tienda

Proyecto práctico de QA para una API ficticia de tienda en línea. Incluye un plan de pruebas basado en riesgos, casos trazables, una plantilla reutilizable para reportar errores y una colección de Postman importable.

> **Estado de ejecución:** los materiales están preparados, pero las comprobaciones de la API todavía no se han ejecutado desde este espacio. No se afirman errores encontrados ni resultados aprobados. Ejecuta la colección y registra la fecha y las evidencias antes de presentar resultados.

## Resumen del proyecto

- **Problema:** los equipos necesitan una forma breve y repetible de comprobar las funciones principales de consulta de productos antes de una publicación.
- **Objetivo:** validar el listado, la búsqueda, el detalle de productos y la respuesta esperada ante un identificador inexistente.
- **Rol de QA:** definir el alcance, diseñar casos basados en riesgos, automatizar comprobaciones de API en Postman y documentar errores con pasos reproducibles.
- **Tecnologías:** Postman, aserciones JavaScript, JSON y Markdown.
- **Objetivo de prueba:** [API de productos DummyJSON](https://dummyjson.com/docs/products), una API pública de demostración.

## Alcance

**Incluye:** `GET /products`, `GET /products/{id}`, `GET /products/search?q=...`; casos de borde (`limit=0`, `skip` fuera de rango, búsqueda sin resultados, id no numérico); código de estado, estructura JSON, campos obligatorios, restricciones básicas de valores y un caso de producto inexistente.

**No incluye:** autenticación, compra, pagos, consistencia de inventario, rendimiento, seguridad, interfaz web ni garantías de servicio en producción. La API es de demostración y puede cambiar o no estar disponible; registra la fecha y la respuesta al ejecutar las pruebas.

## Archivos del repositorio

- [`docs/plan-de-pruebas.md`](docs/plan-de-pruebas.md): objetivo, alcance, riesgos, enfoque y criterios de salida.
- [`docs/casos-de-prueba.csv`](docs/casos-de-prueba.csv): identificadores, pasos, resultados esperados y prioridad.
- [`docs/plantilla-reporte-de-error.md`](docs/plantilla-reporte-de-error.md): plantilla reproducible y lista de evidencias.
- [`docs/registro-de-ejecucion.md`](docs/registro-de-ejecucion.md): tabla para registrar fecha, resultados y evidencia de cada ejecución.
- [`postman/coleccion-pruebas-api-tienda.json`](postman/coleccion-pruebas-api-tienda.json): solicitudes y aserciones listas para importar.

## Ejecutar las comprobaciones

1. Importa el archivo JSON de la colección en Postman.
2. Ejecuta la colección con Collection Runner de Postman o con `newman run postman/coleccion-pruebas-api-tienda.json`, si Newman está instalado.
3. Guarda la fecha de ejecución, el entorno, el resumen y los mensajes de las aserciones fallidas en tus notas de portafolio.
4. Por cada error confirmado, duplica la plantilla de reporte e incluye evidencia de la solicitud y la respuesta, sin datos secretos.

La colección usa directamente la URL pública base y no requiere variables de entorno.

## Descripción para el portafolio

**Pruebas de API para una tienda** es un proyecto de QA enfocado en los endpoints de búsqueda de productos de una API de comercio electrónico de demostración. Definí un alcance acotado y basado en riesgos, documenté casos funcionales y preparé una colección de Postman con aserciones JavaScript para el listado, la búsqueda, el detalle y la respuesta ante un producto inexistente. El entregable es un conjunto reutilizable de pruebas y un flujo para reportar errores. Agrega los resultados después de ejecutar la colección; este repositorio no afirma errores ni resultados que no se hayan verificado.

## Decisiones y desafíos

- Elegí una API pública de demostración para que quienes revisen el proyecto puedan inspeccionar las solicitudes sin credenciales.
- Limité el alcance a la consulta de productos para que el trabajo sea concreto y revisable.
- Usé comprobaciones de estructura y límites en vez de depender de nombres o precios que pueden cambiar.
- Separé la cobertura diseñada de los resultados ejecutados para no insinuar pruebas que no se han corrido.
- El servicio de demostración puede cambiar por su cuenta; registra la fecha y la evidencia de la respuesta para dar contexto a los hallazgos.

## Publicar en GitHub

Crea un repositorio público llamado `shop-api-qa-test-pack` y sube esta carpeta. Cuando el repositorio esté publicado, reemplaza esta sección con su URL. No afirmes que existe un enlace de GitHub hasta que el repositorio esté creado.
