# Pruebas de API para una tienda en línea

Preparé y ejecuté estas pruebas sobre los endpoints de productos de [DummyJSON](https://dummyjson.com/docs/products), una API pública de demostración. El proyecto reúne una colección de Postman y la documentación de los casos cubiertos.

## Alcance

Se probaron el listado y la paginación (`GET /products`), el detalle (`GET /products/{id}`) y la búsqueda (`GET /products/search?q=...`). También se incluyeron límites y respuestas de borde: `limit=0`, un `skip` fuera de rango, una búsqueda sin coincidencias, un id inexistente (`999999`) y un id no numérico (`abc`).

No se probaron autenticación, pagos, rendimiento, seguridad ni interfaz.

## Ejecución

El 29 de noviembre de 2026 ejecuté la colección en Postman: 8 solicitudes y 19 aserciones. Pasaron las 19; no hubo fallos y no encontré errores en esta ejecución. El [registro](registro-de-ejecucion.md) incluye el detalle y el contexto de la corrida.

## Archivos

- [Plan de pruebas](plan-de-pruebas.md)
- [Casos de prueba](casos-de-prueba.csv) — 9 casos con pasos y resultados esperados
- [Registro de ejecución](registro-de-ejecucion.md)
- [Plantilla para reportar errores](plantilla-reporte-de-error.md)
- [Colección de Postman](coleccion-pruebas-api-tienda.json)

## Cómo volver a ejecutarlo

Importa la colección en Postman y pulsa **Run**. También puedes ejecutarla con Newman:

```bash
newman run coleccion-pruebas-api-tienda.json
```

La colección no requiere variables ni credenciales. Esta fue una sola corrida contra una API de demostración, así que los resultados describen únicamente esa ejecución. Para el id no numérico, la documentación no especifica la respuesta esperada; la prueba comprueba que el servicio devuelva un código 4xx.
