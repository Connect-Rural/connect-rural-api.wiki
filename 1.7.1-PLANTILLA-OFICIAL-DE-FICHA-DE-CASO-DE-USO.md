
# CU-CR-XXX · <Nombre del caso de uso>

<!--
═══════════════════════════════════════════════════════════════════════
PLANTILLA OFICIAL DE FICHA DE CASO DE USO — CONNECT RURAL
═══════════════════════════════════════════════════════════════════════

INSTRUCCIONES GENERALES
- Copiar este archivo como CU-CR-XXX.md y reemplazar los marcadores <...>.
- No eliminar secciones: si una no aplica, escribir "No aplica" y justificar en una línea.
- No inventar reglas: si no hay RN aprobadas, indicar el pendiente y la decisión que lo bloquea.
- Mantener los IDs: CU-CR-XXX-RN-YY, CU-CR-XXX-RNF-YY, CU-CR-XXX-CA-YY, CU-CR-XXX-EX-YY.
- El diagrama de flujo usa Mermaid. Debe cubrir el camino feliz y referenciar las
  excepciones por ID (EX-YY).
- Los IDs EX-YY del diagrama deben coincidir con la sección 5.
- No incluir en el diagrama detalles de UI, nombres de tablas, columnas ni endpoints.
- Toda RN debe rastrearse a una decisión (DEC-XXX) o a una regla conocida v0.5.
- Todo CA debe ser verificable (Dado/Cuando/Entonces) y tener al menos uno por cada EX-YY.
═══════════════════════════════════════════════════════════════════════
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

**Ejemplo de redacción correcta:**
> Permitir que el administrador registre y mantenga los habitantes de la comunidad,
> asegurando que no existan duplicados y que la baja conserve trazabilidad.

**Ejemplo de redacción incorrecta (evitar):**
> ~~El administrador entra a la pantalla de habitantes, hace clic en "Nuevo" y llena un formulario con nombre, cédula y teléfono.~~

---

## 2. Alcance

**Incluye:**
- <Sub-escenario o capacidad incluida>

**No incluye:**
- <Lo que queda fuera y en qué CU o release vive>

**Ejemplo:**
> **Incluye:** alta, edición, baja, reactivación, consulta y deduplicación de habitantes.
> **No incluye:** asignación de cargos comunitarios (vive en CU-CR-019); gestión de
> usuarios internos (vive en CU-CR-023).

---

## 3. Flujo principal

1. <Paso 1>
2. <Paso 2>
3. <Paso 3>
4. <...>

**Regla:** el flujo principal describe solo el **camino feliz**. Los desvíos van en la sección 5 (Excepciones).

---

## 4. Diagrama de flujo

<Diagrama en Mermaid. Debe mostrar el camino feliz y los puntos de decisión que
derivan a los flujos de excepción (EX-YY).>

```mermaid
flowchart TD
    A([Inicio]) --> B[<Paso 1 del flujo principal>]
    B --> C{<Punto de decisión>}
    C -- <Condición normal> --> D[<Paso 2>]
    C -- <Condición de excepción> --> E[[EX-01: <nombre de la excepción>]]
    D --> F[<Paso 3>]
    F --> G([Fin])
    E --> H[<Manejo de la excepción>]
    H --> G
```

**Convenciones de nodos:**

| Nodo | Significado |
|---|---|
| `([ ... ])` | Inicio / fin |
| `[ ... ]` | Acción del sistema o del actor |
| `{ ... }` | Punto de decisión |
| `[[ ... ]]` | Referencia a flujo de excepción `EX-YY` |

**Reglas:**
- Cada `[[ ... ]]` del diagrama debe tener su fila en la sección 5.
- El diagrama no incluye UI, tablas ni endpoints.
- Si el CU es muy complejo, se admiten dos bloques Mermaid: "flujo principal" y "flujo de excepción".
- Si la wiki no renderiza Mermaid, exportar a `assets/CU-CR-XXX-flujo.png` y enlazarlo debajo del bloque.

---

## 5. Excepciones y flujos alternativos

<Cada excepción o flujo alternativo debe tener ID `EX-YY`, disparador, manejo y resultado.
La excepción describe **qué pasa cuando el flujo no sigue el camino feliz**; la RN
describe **la regla que lo restringe**.>

| ID | Tipo | Disparador | Manejo | Resultado |
|---|---|---|---|---|
| EX-01 | Excepción | <Condición que interrumpe el flujo> | <Cómo responde el sistema> | <Estado final> |
| EX-02 | Alternativo | <Condición válida distinta del camino feliz> | <Cómo se resuelve> | <Estado final> |

**Ejemplo real (CU-CR-022 — Login):**

| ID | Tipo | Disparador | Manejo | Resultado |
|---|---|---|---|---|
| EX-01 | Excepción | Credenciales inválidas | Incrementar contador de intentos fallidos; mensaje genérico "Credenciales incorrectas" | Sesión no creada; intento auditado |
| EX-02 | Excepción | 3 intentos fallidos acumulados | Bloquear cuenta 20 min; auditar bloqueo | Cuenta bloqueada 20 min |
| EX-03 | Excepción | Usuario sin rol activo | Rechazar login con mensaje genérico; auditar | Sesión no creada |
| EX-04 | Alternativo | Usuario solicita recuperación | Generar token único (expira 30 min); rate limit 5/h; mensaje genérico | Correo enviado o mensaje genérico mostrado |

**Reglas para redactar excepciones:**
- Una excepción **siempre** tiene disparador observable y resultado verificable.
- Si depende de una RN, referenciarla por ID (`CU-CR-XXX-RN-YY`).
- Si depende de una decisión abierta, marcarla como pendiente.
- Si no se puede manejar en el MVP, indicarlo y vincular al CU o release que la cubre.

---

## 6. Sub-escenarios

<Tomados de 06-catalogo/02-sub-escenarios.md. Describir brevemente cada uno.>

| Sub-escenario | Descripción breve |
|---|---|
| <Alta> | <...> |
| <Edición> | <...> |
| <Baja> | <...> |
| <Consulta> | <...> |

---

## 7. Reglas de negocio (RN)

<Esta sección es **obligatoria**. Si el CU tiene comportamientos restringidos,
deben aparecer aquí como RN aprobadas. Si el dominio está bloqueado, se declara
el pendiente y la decisión. **No se inventan reglas.**>

### 7.1 Cómo redactar una RN

| Criterio | Regla |
|---|---|
| **Una sola idea por RN** | Cada RN describe una sola restricción o comportamiento |
| **Verificable** | Debe poder probarse (sí/no) con un caso de prueba |
| **Trazable** | Debe tener respaldo: `DEC-XXX` o regla conocida v0.5 |
| **Sin ambigüedad** | Evitar "apropiado", "razonable", "suficiente" |
| **Sin detalle técnico** | No mencionar tablas, endpoints ni frameworks |
| **Numeración estable** | `CU-CR-XXX-RN-01`, `RN-02`, … sin reutilizar IDs |

### 7.2 Tabla de reglas de negocio

| ID | Regla | Respaldo |
|---|---|---|
| CU-CR-XXX-RN-01 | <Regla> | <DEC-XXX / regla conocida v0.5> |
| CU-CR-XXX-RN-02 | <Regla> | <...> |
| CU-CR-XXX-RN-03 | <...> | <...> |

### 7.3 Ejemplos de RN bien redactadas

**Ejemplo 1 — Restricción de unicidad (CU-CR-019):**
> **CU-CR-019-RN-01:** Un habitante pertenece a un solo comité a la vez. Sin excepciones.
> **Respaldo:** DEC-014.

**Ejemplo 2 — Restricción de integridad (CU-CR-012):**
> **CU-CR-012-RN-01:** Un gasto se registra antes de su pago.
> **Respaldo:** regla conocida v0.5.

**Ejemplo 3 — Restricción de seguridad (CU-CR-022):**
> **CU-CR-022-RN-02:** Bloqueo tras 3 intentos fallidos; duración 20 min; se audita.
> **Respaldo:** DEC-016.

**Ejemplo 4 — Restricción de modelo (CU-CR-023):**
> **CU-CR-023-RN-02:** Un usuario tiene un solo rol.
> **Respaldo:** DEC-017.

### 7.4 Ejemplos de RN mal redactadas (evitar)

| Anti-ejemplo | Por qué está mal | Cómo corregir |
|---|---|---|
| ~~"El sistema debería validar bien los datos."~~ | No verificable, ambiguo | "El sistema rechaza un habitante duplicado por cédula." |
| ~~"Un usuario puede tener varios roles si lo necesita."~~ | Contradice DEC-017 (un usuario = un rol) | Eliminar; si se necesita, crear rol combinado |
| ~~"Los pagos se guardan en la tabla pagos."~~ | Detalle técnico | "Un gasto se registra antes de su pago." |
| ~~"La contraseña debe ser segura."~~ | No verificable | "Contraseña mínimo 8 caracteres, sin requisitos de complejidad." |

### 7.5 Pendiente de decisión

> Si el dominio está bloqueado, **no se inventan RN**. Escribir:
>
> "Sin RN aprobadas. Bloqueado por **DEC-XXX**. Ver [Pendientes](../06-catalogo-casos-de-uso/04-pendientes.md)."

---

## 8. Requisitos no funcionales (RNF)

| ID | Categoría | Requisito |
|---|---|---|
| CU-CR-XXX-RNF-01 | Seguridad | <...> |
| CU-CR-XXX-RNF-02 | Auditoría | <...> |
| CU-CR-XXX-RNF-03 | Rendimiento | <...> |
| CU-CR-XXX-RNF-04 | Integridad | <...> |
| CU-CR-XXX-RNF-05 | Disponibilidad | <...> |

**Categorías aplicables:** Seguridad · Auditoría · Rendimiento · Integridad · Disponibilidad · Usabilidad · Compatibilidad.

**Regla:** aplicar solo las categorías relevantes. Si una no aplica, omitirla (no dejar filas vacías).

**Ejemplo (CU-CR-022):**

| ID | Categoría | Requisito |
|---|---|---|
| CU-CR-022-RNF-01 | Seguridad | Las credenciales viajan sobre HTTPS. |
| CU-CR-022-RNF-02 | Seguridad | La contraseña se almacena con hash seguro. |
| CU-CR-022-RNF-03 | Auditoría | Los intentos fallidos y bloqueos se registran en bitácora. |
| CU-CR-022-RNF-04 | Seguridad | El mensaje de recuperación es genérico (no revela si el correo existe). |

---

## 9. Criterios de aceptación (CA)

<Esta sección es **obligatoria**. Cada CA debe ser verificable por QA en formato
**Dado / Cuando / Entonces**. Debe existir **al menos un CA por cada flujo de
excepción (`EX-YY`)** de la sección 5.>

### 9.1 Cómo redactar un CA

| Criterio | Regla |
|---|---|
| **Formato** | Dado <contexto>, cuando <acción>, entonces <resultado esperado> |
| **Verificable** | QA puede determinar si pasa o falla sin ambigüedad |
| **Independiente** | Un CA no depende de otro para evaluarse |
| **Atómico** | Un solo resultado esperado por CA |
| **Trazable** | Vinculado a una RN (`CU-CR-XXX-RN-YY`) o a una excepción (`EX-YY`) |
| **Sin detalle técnico** | No mencionar endpoints, tablas ni frameworks |

### 9.2 Tabla de criterios de aceptación

| ID | Criterio | Verifica | Verificable por |
|---|---|---|---|
| CU-CR-XXX-CA-01 | Dado <contexto>, cuando <acción>, entonces <resultado esperado>. | CU-CR-XXX-RN-01 | QA |
| CU-CR-XXX-CA-02 | Dado <contexto>, cuando <acción>, entonces <resultado esperado>. | CU-CR-XXX-RN-02 | QA |
| CU-CR-XXX-CA-03 | Dado <contexto de EX-01>, cuando <acción>, entonces <resultado esperado>. | EX-01 | QA |

### 9.3 Ejemplos de CA bien redactados

**Ejemplo 1 — Camino feliz (CU-CR-022):**
> **CU-CR-022-CA-01:** Dado un usuario con rol activo, cuando ingresa credenciales válidas, entonces inicia sesión y es redirigido a su vista inicial.

**Ejemplo 2 — Excepción por RN (CU-CR-022):**
> **CU-CR-022-CA-03:** Dado 3 intentos fallidos consecutivos, cuando ocurre el tercero, entonces la cuenta se bloquea 20 minutos y el bloqueo queda auditado.

**Ejemplo 3 — Restricción de modelo (CU-CR-019):**
> **CU-CR-019-CA-01:** Dado un habitante con un comité asignado, cuando se intenta asignar un segundo comité, entonces el sistema rechaza la operación.

**Ejemplo 4 — Trazabilidad (CU-CR-013):**
> **CU-CR-013-CA-02:** Dado un gasto con una corrección registrada, cuando se consulta el gasto original, entonces el gasto original permanece visible y la corrección aparece como registro trazable.

**Ejemplo 5 — Excepción de seguridad (CU-CR-022):**
> **CU-CR-022-CA-05:** Dado un cambio de contraseña confirmado, cuando un usuario intenta usar una sesión activa previa, entonces la sesión es rechazada por haber sido cerrada.

### 9.4 Ejemplos de CA mal redactados (evitar)

| Anti-ejemplo | Por qué está mal | Cómo corregir |
|---|---|---|
| ~~"El login funciona bien."~~ | No verificable | "Dado un usuario con rol activo, cuando ingresa credenciales válidas, entonces inicia sesión." |
| ~~"El sistema valida todo correctamente."~~ | Ambiguo | Especificar qué valida y con qué resultado |
| ~~"Dado un usuario, cuando hace clic, entonces se guarda en la tabla X."~~ | Detalle técnico | "Dado un habitante nuevo, cuando se confirma el alta, entonces el habitante queda registrado y consultable." |
| ~~"El sistema debe ser rápido."~~ | No verificable | Convertir en RNF con umbral medible |

### 9.5 Cobertura mínima obligatoria

| Elemento a cubrir | CA mínimo |
|---|---|
| Flujo principal | 1 CA |
| Cada RN | 1 CA por RN |
| Cada `EX-YY` | 1 CA por excepción |
| Cada permiso crítico | 1 CA de autorización (rechazo sin permiso) |

---

## 10. Dependencias

<Tomadas de la Matriz de dependencias. Tipos: prerrequisito funcional, prerrequisito
de control, consulta/consumo, condicional, transversal, conceptual.>

| Antecedente | Tipo | Qué verifica QA |
|---|---|---|
| CU-CR-XXX | <Tipo> | <...> |
| CU-CR-YYY | <Tipo> | <...> |

---

## 11. Permisos y autorización

<Permisos atómicos por acción. Nomenclatura modulo.accion. Sin comodines.>

| Acción | Permiso requerido |
|---|---|
| <Acción> | `<modulo.accion>` |
| <Acción> | `<modulo.accion>` |

> Recordatorio: un usuario = un rol; los permisos efectivos son los del rol asignado.
> Ver [Modelo RBAC](../../rbac/README.md).

---

## 12. Auditoría

<Eventos del CU que quedan registrados en bitácora.>

| Evento | Datos registrados |
|---|---|
| <Evento> | <usuario, resultado, timestamp, ...> |
| <Evento> | <...> |

---

## 13. Pendientes

<Si no hay pendientes, escribir "Ninguno".>

| Pendiente | Decisión | Impacto |
|---|---|---|
| <...> | DEC-XXX | <...> |

---

## 14. Referencias

- [Tabla maestra](../06-catalogo-casos-de-uso/01-tabla-maestra.md)
- [Sub-escenarios](../06-catalogo-casos-de-uso/02-sub-escenarios.md)
- [Reglas conocidas](../06-catalogo-casos-de-uso/03-reglas-conocidas.md)
- [Pendientes](../06-catalogo-casos-de-uso/04-pendientes.md)
- [Notas de QA](../06-catalogo-casos-de-uso/05-notas-qa.md)
- [Reglas de negocio](../../reglas-de-negocio/README.md)
- [Decisiones](../../decisiones/README.md)
- [Modelo RBAC](../../rbac/README.md)
- [Matriz de dependencias](../../dependencias/README.md)
