# 📘 Producto

Esta sección reúne la definición funcional de CONNECT RURAL: qué es el sistema,
para quién está pensado, qué alcance tiene el MVP y qué casos de uso lo componen.

Es la fuente de verdad para entender **qué debe hacer el sistema** antes de
revisar reglas de negocio, decisiones, arquitectura o QA.

## Páginas

| Página | Contenido |
|---|---|
| [1.1 Visión y objetivos](producto/01-vision-objetivos) | Propósito, énfasis y evolución del proyecto |
| [1.2 Alcance del MVP](02-alcance-mvp.md) | CUs dentro, fuera y candidatos a MVP-2 |
| [1.3 Glosario del dominio](03-glosario.md) | Términos del negocio y su definición |
| [1.4 Actores y sistemas externos](04-actores-y-sistemas.md) | Quién accede, quién no y qué servicios externos se usan |
| [1.5 Taxonomía de estados y dependencias](05-taxonomia-estados-dependencias.md) | Cómo se clasifica un CU y qué tipos de dependencia existen |
| [1.6 Catálogo de casos de uso](06-catalogo-casos-de-uso/README.md) | Tabla maestra, sub-escenarios, reglas conocidas y notas de QA |

## Regla de lectura

- Un CU **no está implementado** por aparecer aquí; su estado indica su madurez documental.
- Toda regla funcional debe poder rastrearse a un CU y, cuando aplique, a una decisión (`DEC-XXX`).
- Las reglas de negocio detalladas viven en [Reglas de negocio](../reglas-de-negocio/README.md); aquí solo se listan las reglas conocidas por CU.