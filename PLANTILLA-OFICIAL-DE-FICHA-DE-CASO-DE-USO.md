# CU-CR-XXX · <Nombre del caso de uso>

<!--
PLANTILLA OFICIAL DE FICHA DE CASO DE USO
Instrucciones:
- Copiar este archivo como CU-CR-XXX.md y reemplazar los marcadores <...>.
- No eliminar secciones: si una no aplica, escribir "No aplica" y justificar en una línea.
- No inventar reglas: si no hay RN aprobadas, indicar el pendiente y la decisión que lo bloquea.
- Mantener los IDs con el formato CU-CR-XXX-RN-YY, RNF-YY, CA-YY.
-->

| Campo | Valor |
|---|---|
| **ID** | CU-CR-XXX |
| **Nombre** | <Nombre del caso de uso> |
| **Estado** | Confirmado / Parcialmente definido / Pendiente de decisión |
| **Prioridad** | Alta / Media / Baja |
| **Release** | MVP-1 / Post-MVP |
| **Actores** | <Actores del sistema que intervienen> |
| **Permisos** | <`modulo.accion` requeridos por acción> |
| **Decisiones que lo afectan** | DEC-XXX (estado), DEC-YYY (estado) |

---

## 1. Propósito

<Qué resuelve el CU y por qué existe. Dos a cuatro líneas. Sin detalles de implementación.>

## 2. Alcance

**Incluye:**
- <Sub-escenario o capacidad incluida>

**No incluye:**
- <Lo que queda fuera y en qué CU o release vive>

## 3. Flujo principal

1. <Paso 1>
2. <Paso 2>
3. <Paso 3>
4. <...>

## 4. Sub-escenarios

<Tomados de 06-catalogo/02-sub-escenarios.md. Describir brevemente cada uno.>

| Sub-escenario | Descripción breve |
|---|---|
| <Alta> | <...> |
| <Edición> | <...> |
| <Baja> | <...> |
| <Consulta> | <...> |

## 5. Reglas de negocio (RN)

<Solo reglas aprobadas. Si no hay, indicar el pendiente y la decisión.>

| ID | Regla | Respaldo |
|---|---|---|
| CU-CR-XXX-RN-01 | <Regla> | <DEC-XXX / regla conocida v0.5> |
| CU-CR-XXX-RN-02 | <Regla> | <...> |

> **Pendiente de decisión:** si el dominio está bloqueado, escribir aquí:
> "Sin RN aprobadas. Bloqueado por DEC-XXX. Ver [Pendientes](../06-catalogo-casos-de-uso/04-pendientes.md)."

## 6. Requisitos no funcionales (RNF)

| ID | Categoría | Requisito |
|---|---|---|
| CU-CR-XXX-RNF-01 | Seguridad | <...> |
| CU-CR-XXX-RNF-02 | Auditoría | <...> |
| CU-CR-XXX-RNF-03 | Rendimiento | <...> |
| CU-CR-XXX-RNF-04 | Integridad | <...> |
| CU-CR-XXX-RNF-05 | Disponibilidad | <...> |

> Aplicar solo las categorías relevantes. Si una categoría no aplica, omitirla.

## 7. Criterios de aceptación (CA)

<Formato Dado / Cuando / Entonces. Cada CA debe ser verificable por QA.>

| ID | Criterio | Verificable por |
|---|---|---|
| CU-CR-XXX-CA-01 | Dado <contexto>, cuando <acción>, entonces <resultado esperado>. | QA |
| CU-CR-XXX-CA-02 | Dado <contexto>, cuando <acción>, entonces <resultado esperado>. | QA |
| CU-CR-XXX-CA-03 | Dado <contexto>, cuando <acción>, entonces <resultado esperado>. | QA |

## 8. Dependencias

<Tomadas de la Matriz de dependencias. Tipos: prerrequisito funcional, prerrequisito
de control, consulta/consumo, condicional, transversal, conceptual.>

| Antecedente | Tipo | Qué verifica QA |
|---|---|---|
| CU-CR-XXX | <Tipo> | <...> |
| CU-CR-YYY | <Tipo> | <...> |

## 9. Permisos y autorización

<Permisos atómicos por acción. Nomenclatura modulo.accion. Sin comodines.>

| Acción | Permiso requerido |
|---|---|
| <Acción> | `<modulo.accion>` |
| <Acción> | `<modulo.accion>` |

> Recordatorio: un usuario = un rol; los permisos efectivos son los del rol asignado.
> Ver [Modelo RBAC](../../rbac/README.md).

## 10. Auditoría

<Eventos del CU que quedan registrados en bitácora.>

| Evento | Datos registrados |
|---|---|
| <Evento> | <usuario, resultado, timestamp, ...> |
| <Evento> | <...> |

## 11. Pendientes

<Si no hay pendientes, escribir "Ninguno".>

| Pendiente | Decisión | Impacto |
|---|---|---|
| <...> | DEC-XXX | <...> |

## 12. Referencias

- [Tabla maestra](../06-catalogo-casos-de-uso/01-tabla-maestra.md)
- [Sub-escenarios](../06-catalogo-casos-de-uso/02-sub-escenarios.md)
- [Reglas conocidas](../06-catalogo-casos-de-uso/03-reglas-conocidas.md)
- [Pendientes](../06-catalogo-casos-de-uso/04-pendientes.md)
- [Notas de QA](../06-catalogo-casos-de-uso/05-notas-qa.md)
- [Reglas de negocio](../../reglas-de-negocio/README.md)
- [Decisiones](../../decisiones/README.md)
- [Modelo RBAC](../../rbac/README.md)
- [Matriz de dependencias](../../dependencias/README.md)