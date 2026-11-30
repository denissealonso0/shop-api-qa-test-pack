# Pruebas de API de una tienda en línea

Proyecto de QA sobre los endpoints de consulta de productos de [DummyJSON](https://dummyjson.com/docs/products), una API pública de demostración. Incluye plan de pruebas, casos de prueba, una colección de Postman con aserciones y una plantilla para reportar errores.

## Qué se probó

- `GET /products`: listado y paginación (`limit`, `skip`)
- `GET /products/{id}`: detalle de un producto
- `GET /products/search?q=...`: búsqueda
- Casos de borde: `limit=0`, `skip` fuera de rango, búsqueda sin resultados, id inexistente (`999999`) e id no numérico (`abc`)

Quedan fuera: autenticación, pagos, rendimiento, seguridad e interfaz.

## Resultado

Ejecución del 29/11/2026 con el Collection Runner de Postman: 8 solicitudes, 19 aserciones, **19 aprobadas y 0 fallidas**. No se encontraron errores. El detalle está en [`docs/registro-de-ejecucion.md`](docs/registro-de-ejecucion.md).

Es una sola ejecución contra una API de demostración que puede cambiar, por eso el registro incluye fecha y contexto.

## Estructura

- [`docs/plan-de-pruebas.md`](docs/plan-de-pruebas.md): objetivo, alcance, riesgos y criterios de salida
- [`docs/casos-de-prueba.csv`](docs/casos-de-prueba.csv): 9 casos con pasos, resultado esperado y solicitud asociada
- [`docs/registro-de-ejecucion.md`](docs/registro-de-ejecucion.md): resultados de la ejecución
- [`docs/plantilla-reporte-de-error.md`](docs/plantilla-reporte-de-error.md): plantilla para documentar errores
- [`postman/coleccion-pruebas-api-tienda.json`](postman/coleccion-pruebas-api-tienda.json): colección lista para importar

## Cómo ejecutarlo

1. Importa `postman/coleccion-pruebas-api-tienda.json` en Postman.
2. Pulsa **Run** en la colección. No necesita variables ni credenciales.
3. Con Newman: `newman run postman/coleccion-pruebas-api-tienda.json`

## Decisiones

- Usé una API pública para que cualquiera pueda reproducir las pruebas sin credenciales.
- Acoté el alcance a la consulta de productos para poder cerrarlo completo.
- Las aserciones validan estructura y tipos, no nombres ni precios, que pueden cambiar.
- En el caso del id no numérico solo se exige un error 4xx, porque la documentación no define ese comportamiento; el servicio respondió 404.
