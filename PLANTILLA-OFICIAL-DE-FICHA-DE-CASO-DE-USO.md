# CU-CR-XXX · <Nombre del caso de uso>

<!--
PLANTILLA OFICIAL DE FICHA DE CASO DE USO
Instrucciones:
- Copiar este archivo como CU-CR-XXX.md y reemplazar los marcadores <...>.
- No eliminar secciones: si una no aplica, escribir "No aplica" y justificar en una línea.
- No inventar reglas: si no hay RN aprobadas, indicar el pendiente y la decisión que lo bloquea.
- Mantener los IDs con el formato CU-CR-XXX-RN-YY, RNF-YY, CA-YY, EX-YY.
- El diagrama de flujo usa Mermaid. Si la herramienta de wiki no lo soporta, exportar
  la imagen y enlazarla, conservando el bloque Mermaid como fuente.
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

> El flujo principal describe **solo el camino feliz**. Las desviaciones, errores y
> validaciones fallidas se documentan en la sección 5 (Excepciones).

## 4. Diagrama de flujo

<Diagrama del flujo principal y sus principales ramas de excepción. Usar Mermaid
`flowchart` para flujos con decisiones; usar `sequenceDiagram` cuando la interacción
entre actores y sistema sea el foco. Un solo diagrama por ficha; si se requieren
varios, enlazarlos.>

```mermaid
flowchart TD
    A([Inicio]) --> B[<Paso 1>]
    B --> C{<Decisión / validación>}
    C -- Sí --> D[<Paso 2>]
    C -- No --> E[<Excepción EX-01>]
    D --> F{<Decisión / validación>}
    F -- Sí --> G[<Paso 3>]
    F -- No --> H[<Excepción EX-02>]
    G --> I([Fin: éxito])
    E --> I2([Fin: error])
    H --> I2