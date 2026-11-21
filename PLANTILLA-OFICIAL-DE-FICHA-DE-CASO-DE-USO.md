# 1.7 Fichas de casos de uso

Especificación detallada de cada caso de uso del MVP. Cada ficha describe **qué hace
el CU**, con su **flujo**, **diagrama de flujo**, **sub-escenarios**, **excepciones**,
**reglas de negocio (RN)**, **requisitos no funcionales (RNF)**, **criterios de
aceptación (CA)**, **dependencias**, **permisos**, **auditoría** y **pendientes**.

## Relación con el catálogo

| Sección | Responde a |
|---|---|
| [1.6 Catálogo de casos de uso](../06-catalogo-casos-de-uso/README.md) | *¿Qué CUs existen y en qué estado están?* |
| **1.7 Fichas de casos de uso** (esta sección) | *¿Qué hace exactamente cada CU?* |

La ficha **referencia** reglas y decisiones; no las reescribe. Las reglas aprobadas
viven en [Reglas de negocio](../../reglas-de-negocio/README.md); las decisiones en
[Decisiones](../../decisiones/README.md).

## Reglas de lectura

- Una ficha **no está completa** si le faltan flujo, diagrama, excepciones, RN, RNF o CA; su **estado** lo indica.
- Una ficha con **Pendiente de decisión** **no se implementa** hasta que la decisión indicada se cierre y la ficha se actualice.
- Cerrar una decisión **no equivale a implementar** el CU.
- Toda regla de una ficha debe poder rastrearse a un ID `CU-CR-XXX-RN-YY` y, cuando aplique, a una decisión `DEC-XXX`.
- Si una ficha no tiene RN aprobadas, se indica el pendiente y **no se inventan reglas**.
- Toda **excepción** debe poder rastrearse a una RN, a una decisión o a un RNF. Si no, se registra como pendiente.
- El **diagrama de flujo** debe ser coherente con el flujo principal y las excepciones; si divergen, prevalece el texto y se corrige el diagrama.

## Convención de identificadores

| Prefijo | Significado | Ejemplo |
|---|---|---|
| `CU-CR-XXX` | Caso de uso | `CU-CR-022` |
| `CU-CR-XXX-RN-YY` | Regla de negocio del CU | `CU-CR-022-RN-01` |
| `CU-CR-XXX-RNF-YY` | Requisito no funcional del CU | `CU-CR-022-RNF-01` |
| `CU-CR-XXX-CA-YY` | Criterio de aceptación del CU | `CU-CR-022-CA-01` |
| `CU-CR-XXX-EX-YY` | Excepción del CU | `CU-CR-022-EX-01` |
| `DEC-XXX` | Decisión que respalda o bloquea | `DEC-016` |

## Estado de las fichas (21 CUs dentro del MVP)

| CU | Nombre | Estado | Decisiones que lo afectan | Ficha |
|---|---|---|---|---|
| CU-CR-001 | Administrar configuración y catálogos operativos | Parcialmente definido | DEC-009, DEC-010 | [Ver](CU-CR-001.md) |
| CU-CR-003 | Registrar y administrar habitantes | Parcialmente definido | DEC-008 | [Ver](CU-CR-003.md) |
| CU-CR-004 | Configurar cooperaciones recurrentes | Parcialmente definido | DEC-006 | [Ver](CU-CR-004.md) |
| CU-CR-005 | Generar y revisar obligaciones | Parcialmente definido | DEC-006 | [Ver](CU-CR-005.md) |
| CU-CR-006 | Registrar pagos y anticipos de cooperaciones | Pendiente de decisión | DEC-001 | [Ver](CU-CR-006.md) |
| CU-CR-007 | Calcular y administrar recargos | Pendiente de decisión | DEC-006 | [Ver](CU-CR-007.md) |
| CU-CR-008 | Registrar y administrar multas | Parcialmente definido | — | [Ver](CU-CR-008.md) |
| CU-CR-009 | Administrar pagos de multas | Pendiente de decisión | DEC-002 | [Ver](CU-CR-009.md) |
| CU-CR-010 | Administrar catálogo de multas | Parcialmente definido | DEC-009 | [Ver](CU-CR-010.md) |
| CU-CR-011 | Administrar personas externas | Parcialmente definido | DEC-010 | [Ver](CU-CR-011.md) |
| CU-CR-012 | Registrar y administrar gastos | Parcialmente definido | — | [Ver](CU-CR-012.md) |
| CU-CR-013 | Registrar pagos, correcciones y reembolsos de gastos | Parcialmente definido | — | [Ver](CU-CR-013.md) |
| CU-CR-014 | Gestionar reuniones, asistentes y acuerdos | Parcialmente definido | — | [Ver](CU-CR-014.md) |
| CU-CR-017 | Emitir y consultar documentos | Parcialmente definido | DEC-013 | [Ver](CU-CR-017.md) |
| CU-CR-018 | Administrar plantillas documentales | Parcialmente definido | DEC-015 (cerrada) | [Ver](CU-CR-018.md) |
| CU-CR-019 | Administrar comités y cargos | Parcialmente definido | DEC-014 (cerrada) | [Ver](CU-CR-019.md) |
| CU-CR-020 | Generar cortes y rendición de cuentas | Pendiente de decisión | DEC-007 | [Ver](CU-CR-020.md) |
| CU-CR-021 | Consultar reportes e historial | Pendiente de decisión | DEC-012 | [Ver](CU-CR-021.md) |
| CU-CR-022 | Gestionar autenticación, recuperación y sesiones | Parcialmente definido | DEC-016 (cerrada) | [Ver](CU-CR-022.md) |
| CU-CR-023 | Gestionar permisos, roles y usuarios | Parcialmente definido | DEC-017 (cerrada) | [Ver](CU-CR-023.md) |
| CU-CR-025 | Consultar bitácora de auditoría | Parcialmente definido | DEC-011 | [Ver](CU-CR-025.md) |

> Los CUs fuera del MVP (002, 015, 016, 024, 026) **no tienen ficha** en esta sección.
> Si se incorporan al alcance por decisión, se crea su ficha y se actualiza esta tabla.

## Fichas core

Las fichas de **CU-CR-022, CU-CR-023, CU-CR-001 y CU-CR-003** son la base del sistema
(autenticación, autorización, configuración y habitantes) y alimentan al resto de CUs.
Se priorizan para completarse primero. El orden de ejecución vive en el board externo,
no en esta wiki.

## Cómo crear una ficha nueva

1. Copiar [`_plantilla.md`](_plantilla.md) a `CU-CR-XXX.md`.
2. Completar la cabecera (ID, nombre, estado, prioridad, release, actores, permisos, decisiones).
3. Redactar propósito y alcance.
4. Escribir el flujo principal.
5. Dibujar el diagrama de flujo (Mermaid) coherente con el flujo principal.
6. Listar sub-escenarios (tomados de [Sub-escenarios](../06-catalogo-casos-de-uso/02-sub-escenarios.md)).
7. Registrar excepciones con ID (`CU-CR-XXX-EX-YY`), su disparador y su manejo.
8. Registrar RN **solo si están aprobadas**; si no, indicar el pendiente y la decisión.
9. Definir RNF y CA verificables.
10. Declarar dependencias (tomadas de [Matriz de dependencias](../../dependencias/README.md)).
11. Listar permisos atómicos (tomados de [Modelo RBAC](../../rbac/README.md)).
12. Registrar eventos de auditoría.
13. Enlazar reglas, decisiones y notas de QA en la sección de referencias.
14. Añadir la fila correspondiente a la tabla de estado de este README.
15. Añadir el enlace a la ficha en la [tabla maestra](../06-catalogo-casos-de-uso/01-tabla-maestra.md).

## Definición de "ficha completa"

Una ficha se considera completa cuando:

- Tiene **flujo principal**.
- Tiene **diagrama de flujo** coherente con el flujo y las excepciones.
- Tiene **sub-escenarios**.
- Tiene **excepciones** identificadas con ID, disparador y manejo, o la declaración explícita de que no aplican.
- Tiene **al menos una RN** por cada comportamiento relevante, o el pendiente explícito.
- Tiene **RNF** aplicables (seguridad, auditoría, rendimiento, integridad).
- Tiene **CA verificables** (formato Dado/Cuando/Entonces).
- Tiene **dependencias** declaradas con su tipo.
- Tiene **permisos** atómicos por acción.
- Tiene **eventos de auditoría** identificados.
- No tiene pendientes sin decisión asociada.

> Una ficha completa **no implica** que el CU esté implementado.
> La implementación y su validación se reflejan con evidencia en QA y en el board externo.