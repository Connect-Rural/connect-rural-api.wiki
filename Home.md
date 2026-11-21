# 🏠 CONNECT RURAL

> **Sistema de gestión comunitaria, administrativa y financiera.**
> Centraliza el registro y seguimiento de operaciones administrativas y financieras
> con información organizada, trazable y consistente.

---

## 🎯 ¿Qué es CONNECT RURAL?

CONNECT RURAL es un proyecto de software orientado a facilitar la administración
de una comunidad. Parte de un **MVP para una comunidad piloto** y contempla una
evolución futura hacia un modelo **SaaS multi-comunidad**.

**Énfasis del proyecto:**
- Trazabilidad de los movimientos
- Integridad de la información
- Claridad de los procesos

---

## 📦 Alcance del MVP (21 CUs dentro · 5 fuera)

| Ámbito funcional | Casos de uso principales |
|---|---|
| **Cooperaciones** | 004 · Configurar cooperaciones recurrentes |
| **Obligaciones y pagos** | 005 · Generar obligaciones · 006 · Registrar pagos |
| **Multas y recargos** | 007 · Recargos · 008 · Multas · 009 · Pagos de multas · 010 · Catálogo de multas |
| **Gastos y reembolsos** | 012 · Gastos · 013 · Pagos, correcciones y reembolsos |
| **Cortes y rendición** | 020 · Cortes y rendición de cuentas |
| **Administración** | 001 · Configuración · 003 · Habitantes · 011 · Personas externas |
| **Organización** | 014 · Reuniones · 019 · Comités y cargos |
| **Documentos** | 017 · Emitir documentos · 018 · Plantillas documentales |
| **Acceso y control** | 022 · Autenticación · 023 · Permisos, roles y usuarios · 025 · Bitácora |
| **Consulta** | 021 · Reportes e historial |

> **Fuera del MVP:** 002, 015, 016, 024, 026.
> **Candidatos a mover a MVP-2 si el alcance aprieta:** 014, 018, 019, 021, 025.

📄 [Ver catálogo completo de casos de uso →](producto/catalogo-casos-de-uso.md)

---

## 🧭 Navegación rápida por área

| Área | Qué encontrarás |
|---|---|
| 📘 [Producto](producto/README.md) | Visión, alcance, glosario, actores, catálogo de CUs |
| 📏 [Reglas de negocio](reglas-de-negocio/README.md) | Comportamientos aprobados y restricciones funcionales |
| ⚖️ [Decisiones](decisiones/README.md) | Registro de decisiones cerradas y abiertas |
| 🔐 [Modelo RBAC](rbac/README.md) | Permisos atómicos, roles, reglas de autorización |
| 🔗 [Matriz de dependencias](dependencias/README.md) | Relaciones entre CUs y verificación QA |
| 🏗️ [Arquitectura](arquitectura/README.md) | Componentes, responsabilidades e integración |
| 🗄️ [Datos](datos/README.md) | Modelo relacional, relaciones e integridad |
| 🔌 [API](api/README.md) | Contratos, endpoints, permisos y errores |
| 💻 [Desarrollo](desarrollo/README.md) | Instalación, convenciones y repositorios |
| ✅ [QA](qa/README.md) | Casos de prueba, validación y evidencias |
| 📅 [Planificación](planificacion/README.md) | Backlog (referencia), hitos, dependencias y bloqueos |
| 📝 [Changelog](changelog/README.md) | Historial de versiones y cambios |

---

## 📌 Estado de la documentación

- **Fase:** definición, consolidación funcional y preparación de la implementación del MVP.
- **Versión documental vigente:** Catálogo de casos de uso **v0.5** (21/11/2026).
- **Decisiones cerradas:** 7.
- **Decisiones abiertas:** 10.
- **CUs dentro del MVP:** 21 · **Fuera:** 5.

> ⚠️ **La existencia de una especificación no implica que su implementación esté terminada.**
> El avance se refleja con evidencia verificable: requisitos documentados, decisiones
> registradas, artefactos técnicos, pruebas y entregables. Para el seguimiento operativo,
> consulta el board/backlog externo enlazado en [Planificación](planificacion/README.md).

### 🔓 Decisiones abiertas que bloquean fichas de CU

| Decisión | Impacta | Dueño |
|---|---|---|
| DEC-001 · Liquidación cooperación con recargos | 006, 007 | Producto + Tesorería |
| DEC-002 · Pagos de multas | 009 | Producto + Tesorería |
| DEC-006 · Recargos, periodicidades, calendario | 004, 005, 007 | Tesorería + Producto |
| DEC-007 · Cortes | 020 | Producto |
| DEC-008 · Campos de habitante | 003 | Producto |
| DEC-009 · Catálogo de multas | 001, 010 | Producto |
| DEC-010 · Personas externas | 001, 011 | Producto |
| DEC-011 · Bitácora | 025 | Producto + TI |
| DEC-012 · Reportes del MVP | 021 | Producto + Operaciones |
| DEC-013 · Documentos | 017 | Producto |

📄 [Ver todas las decisiones abiertas →](decisiones/abiertas.md)

---

## 🏗️ Referencia tecnológica

| Capa | Tecnología |
|---|---|
| Frontend | React · TypeScript · Tailwind CSS · PrimeReact |
| Datos y navegación | TanStack Query · TanStack Router |
| Backend | Java · Spring Boot |
| Base de datos | PostgreSQL |
| Integración | API REST documentada |
| Control de versiones | GitHub (repos frontend y backend independientes) |

📄 [Ver arquitectura completa →](arquitectura/README.md)

---

## 📐 Principios de trabajo

1. **Reglas de negocio explícitas** — ninguna regla financiera depende de suposiciones del desarrollador.
2. **Trazabilidad** — las operaciones relevantes conservan historial y justificación.
3. **Integridad financiera** — registros, pagos, saldos y correcciones mantienen consistencia.
4. **Cambios controlados** — las decisiones aprobadas se conservan y los cambios se documentan.
5. **Desarrollo incremental** — cada funcionalidad tiene alcance definido y criterios verificables.
6. **Evolución gradual** — preparado para múltiples comunidades sin complejidad innecesaria en el MVP.

---

## 📚 Cómo usar esta Wiki

- Consulta los **requisitos** antes de implementar una funcionalidad.
- Revisa las **reglas de negocio** antes de definir su comportamiento técnico.
- Usa la **arquitectura** y los **contratos API** como referencia de integración.
- Verifica los **criterios de aceptación** y **casos de prueba** antes de dar por terminada una funcionalidad.
- Registra las **decisiones nuevas** y sus motivos en la sección correspondiente.
- Si hay **conflicto documental**, conserva la discrepancia como pendiente hasta recuperar o aprobar la decisión aplicable.

> **Regla fundamental:** documentar una propuesta no equivale a aprobarla;
> aprobar un requisito no equivale a implementarlo;
> implementar una funcionalidad no equivale a validarla.

---

## 🔗 Recursos

- Frontend: *[pendiente de enlace]*
- Backend: *[pendiente de enlace]*
- Backlog del MVP: *[enlace al board externo]*
- Registro de decisiones: [sección Decisiones](decisiones/README.md)

---

## 📋 Mantenimiento

Esta Wiki debe mantenerse alineada con los requisitos aprobados, los contratos
vigentes y la implementación real. Cada cambio relevante debe indicar **qué se
modificó, por qué y qué artefactos relacionados necesitan actualizarse.**