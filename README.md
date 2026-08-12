# Urban Grocers — Pruebas de API

Proyecto de aseguramiento de calidad sobre el servicio de creación de kits de productos y el cálculo de costo de entrega de una aplicación de delivery.

**Angela Latorre Acurio** · QA Engineer · TripleTen · 2026

---

## Resumen

| Métrica | Valor |
|---|---|
| Endpoints cubiertos | 2 |
| Casos de prueba diseñados | 47 |
| Casos ejecutables en la colección de Postman | 9 |
| Fallos detectados | 29 |
| Defectos únicos reportados | 5 |
| Zonas grises documentadas | 3 |

> **Sobre la diferencia entre 47 y 9:** los 47 casos de prueba están diseñados y documentados en
> [`casos-de-prueba/`](casos-de-prueba/), con precondiciones, pasos, datos y resultado esperado.
> La colección de Postman contiene los **9 casos representativos** de cada clase de equivalencia
> y de cada valor límite: son los que ejecutan de forma automática la cobertura del diseño.
> Ejecutar las 47 variantes una por una en Postman habría sido redundante — varias comparten
> la misma clase de equivalencia y, por definición, el mismo resultado esperado.

---

## Objetivo

Contrastar el comportamiento real de la API contra la documentación técnica y las reglas de negocio especificadas, para determinar si el servicio podía liberarse.

## Alcance

**Dentro del alcance:** creación de kits de productos, cálculo del costo de entrega, validación de límites de negocio (cantidad de artículos, peso y horario de atención), códigos de estado HTTP y estructura de las respuestas.

**Fuera del alcance:** pruebas de carga, seguridad y rendimiento.

## Técnicas aplicadas

- Partición de equivalencias
- Análisis de valores límite
- Pruebas positivas y negativas
- Validación de estructura de respuesta

---

## Hallazgo destacado

El cálculo del costo de entrega aceptaba como válidos pedidos que violaban **todos** los umbrales de negocio al mismo tiempo: 16 artículos, 6.1 kg de peso y un horario fuera de atención.

Esto reveló que la regla de negocio estaba especificada en los requisitos pero **no tenía ninguna validación implementada** en el servicio.

## Enfoque del reporte

Los 29 fallos detectados no se reportaron uno por uno. Analicé los patrones en las respuestas del servicio y los agrupé por causa raíz, lo que dio como resultado **5 defectos únicos** en Jira.

Desarrollo recibió un backlog accionable de 5 tickets en lugar de 29 redundantes.

## Zonas grises

Documenté 3 escenarios donde la especificación no definía el comportamiento esperado. En lugar de reportarlos como defectos —lo que habría sido incorrecto, porque no hay contra qué contrastar— los convertí en preguntas concretas para el equipo de producto.

Ver [`docs/zonas-grises.md`](docs/zonas-grises.md).

---

## Contenido del repositorio

| Carpeta | Qué contiene |
|---|---|
| [`postman/`](postman/) | Colección con los 9 casos ejecutables, cada uno con su descripción y sus tests |
| [`casos-de-prueba/`](casos-de-prueba/) | Los 47 casos diseñados, con precondiciones, pasos y resultado esperado |
| [`defectos/`](defectos/) | Informe de los 5 defectos con sus capturas |
| [`docs/`](docs/) | Zonas grises y notas de análisis de requisitos |

## Cómo reproducir las pruebas

1. Descarga `postman/urban-grocers.postman_collection.json`
2. En Postman: *Import* → selecciona el archivo
3. Abre la colección → pestaña *Variables* → reemplaza `base_url` por la URL vigente del entorno
4. Ejecuta la colección con el *Collection Runner*

> El entorno de pruebas de TripleTen es efímero: la URL cambia en cada sesión, por eso está
> parametrizada en una única variable y no escrita dentro de cada petición.

Cada petición documenta en su descripción el objetivo, la técnica de diseño aplicada, los datos
de entrada y el resultado esperado. Los tests validan el código de estado y el tiempo de respuesta.

---

## Herramientas

Postman · APIs REST · códigos de estado HTTP · validación de estructura JSON · Jira

## Contacto

**Angela Latorre Acurio** — QA Engineer
[LinkedIn](https://www.linkedin.com/in/angelatorreqa) · angelatorre1931@gmail.com
