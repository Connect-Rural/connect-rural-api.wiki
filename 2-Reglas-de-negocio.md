Esta sección reúne los comportamientos aprobados y las restricciones funcionales
del sistema. Es la referencia obligatoria antes de definir el comportamiento
técnico de cualquier funcionalidad.

## Principio rector

> **Ninguna regla financiera debe depender de suposiciones del desarrollador.**
> Si una regla no está aquí, no está aprobada. Si un dominio no tiene reglas,
> se registra como pendiente y se vincula a la decisión que lo bloquea.

## Páginas

| Página | Contenido |
|---|---|
| [2.1 Reglas financieras](01-financieras.md) | Cooperaciones, obligaciones y recargos |
| [2.2 Reglas de multas y pagos](02-multas-y-pagos.md) | Multas, catálogo de multas y pagos de multas |
| [2.3 Reglas de gastos y reembolsos](03-gastos-y-reembolsos.md) | Registro, pago, corrección y reembolso de gastos |
| [2.4 Reglas de comités y cargos](04-comites-y-cargos.md) | Pertenencia, cargos vigentes e historial |
| [2.5 Reglas de plantillas documentales](05-plantillas-documentales.md) | Vigor, edición y aplicación de plantillas |
| [2.6 Reglas de autenticación (AUTH-01)](06-autenticacion.md) | Contraseña, bloqueo, sesión y recuperación |
| [2.7 Reglas RBAC](07-rbac.md) | Permisos, roles y usuarios |

## Convención de identificadores

| Prefijo | Significado | Ejemplo |
|---|---|---|
| `CU-CR-XXX-RN-YY` | Regla de negocio asociada a un CU | `CU-CR-013-RN-01` |
| `RN-YY` | Regla RBAC de referencia | `RN-01` |
| `DEC-XXX` | Decisión que respalda o bloquea la regla | `DEC-016` |

## Regla de lectura

- Una regla **aprobada** debe poder rastrearse a un CU y, cuando aplique, a una decisión.
- Una regla **pendiente** debe indicar la decisión que la bloquea.
- La wiki no duplica reglas: si una regla vive en una decisión cerrada, se referencia.