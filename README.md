# Urban Grocers — Pruebas de API

Proyecto de aseguramiento de calidad sobre el servicio de creación de kits de productos y el cálculo de costo de entrega de una aplicación de delivery.

**Angela Latorre Acurio** · QA Engineer · TripleTen · 2026

---

## Resumen

| Métrica | Valor |
|---|---|
| Endpoints cubiertos | 2 |
| Casos de prueba diseñados | 47 |
| Fallos detectados | 29 |
| Defectos únicos reportados | 5 |
| Zonas grises documentadas | 3 |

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
| [`postman/`](postman/) | Colección de Postman lista para importar |
| [`casos-de-prueba/`](casos-de-prueba/) | Los 47 casos con precondiciones, pasos y resultado esperado |
| [`defectos/`](defectos/) | Informe de los 5 defectos con sus capturas |
| [`docs/`](docs/) | Zonas grises y notas de análisis de requisitos |

## Cómo reproducir las pruebas

1. Descarga el archivo de la carpeta `postman/`
2. En Postman: *Import* → selecciona el archivo
3. Configura la variable de entorno `base_url`
4. Ejecuta la colección con el *Collection Runner*

---

## Herramientas

Postman · APIs REST · códigos de estado HTTP · validación de estructura JSON · Jira

## Contacto

**Angela Latorre Acurio** — QA Engineer
[LinkedIn](https://www.linkedin.com/in/angelatorreqa) · angelatorre1931@gmail.com
