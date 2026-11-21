# 🏠 CONNECT RURAL 

**Sistema de gestión comunitaria, administrativa y financiera.**

CONNECT RURAL es un proyecto de software orientado a facilitar la administración de una comunidad, centralizando el registro y seguimiento de sus operaciones administrativas y financieras mediante información organizada, trazable y consistente.

Esta Wiki reúne los requisitos funcionales, las reglas de negocio, las decisiones de producto, la arquitectura y las guías técnicas necesarias para construir, validar y mantener el sistema.

---

## 🎯 Objetivo del proyecto

Desarrollar un sistema que permita gestionar las operaciones administrativas y financieras de una comunidad, con énfasis en la **trazabilidad** de los movimientos, la **integridad** de la información y la **claridad** de los procesos.

El proyecto parte de un MVP para una comunidad piloto y contempla una evolución futura hacia un modelo SaaS capaz de atender múltiples comunidades.

---

## 📦 Alcance del MVP

El MVP se organiza alrededor de los siguientes ámbitos funcionales:

- **Cooperaciones:** configuración y administración de aportaciones comunitarias recurrentes.
- **Obligaciones y pagos:** seguimiento de adeudos, vencimientos, pagos y saldos pendientes.
- **Multas y recargos:** administración de multas, vencimientos, recargos y las operaciones permitidas sobre ellos.
- **Gastos y reembolsos:** registro, seguimiento y trazabilidad de los movimientos asociados a gastos.
- **Cortes de caja y entrega de responsabilidades:** consolidación de información financiera y documentación de la entrega administrativa.

El alcance definitivo de cada módulo se determina mediante los requisitos y las decisiones funcionales documentadas. Las funcionalidades fuera del MVP deben identificarse expresamente y no incorporarse por suposición.

> **Alcance vigente (DEC-003):** 21 CUs dentro del MVP-1 · 5 fuera (002, 015, 016, 024, 026).
> Candidatos a mover a MVP-2 si el cronograma aprieta: 014, 018, 019, 021, 025.

---

## 🧭 Documentación del proyecto

| Área | Contenido |
|---|---|
| [Producto](producto) | Visión, alcance, módulos y casos de uso |
| [Reglas de negocio](reglas-negocio) | Comportamientos aprobados y restricciones funcionales |
| [Decisiones](decisiones) | Registro de decisiones, propuestas y asuntos pendientes |
| [Seguridad y RBAC](seguridad-rbac) | Modelo de permisos, roles y usuarios |
| [Arquitectura](arquitectura) | Componentes, responsabilidades e integración |
| [Datos](datos) | Modelo relacional, relaciones e integridad |
| [API](api) | Contratos, endpoints, permisos y errores |
| [Desarrollo](desarrollo) | Instalación, configuración y convenciones de código |
| [QA](qa) | Casos de prueba, validación y evidencias |
| [Planificación](planificacion) | Backlog, dependencias, hitos y bloqueos |

Consulta la barra lateral para acceder a las páginas específicas de cada área.

---

## 🏗️ Referencia tecnológica

- **Frontend:** React, TypeScript y Tailwind CSS.
- **Componentes de interfaz:** PrimeReact cuando resulte apropiado.
- **Gestión de datos y navegación:** TanStack Query y TanStack Router.
- **Backend:** Java con Spring Boot.
- **Base de datos:** PostgreSQL.
- **Integración:** API REST documentada.
- **Control de versiones:** GitHub, con repositorios independientes para frontend y backend.

La arquitectura y las decisiones técnicas definitivas deben consultarse en su documentación correspondiente.

---

## 📌 Estado del proyecto

El proyecto se encuentra en la fase de **definición, consolidación funcional y preparación de la implementación del MVP**.

El bloque de la **semana 1 está cerrado** (7 decisiones: DEC-003, 004, 005, 014, 015, 016, 017). Quedan **10 decisiones abiertas** (semana 2–3) que bloquean la línea financiera y varios CUs core.

El avance debe reflejarse mediante evidencia verificable: requisitos documentados, decisiones registradas, artefactos técnicos, pruebas y entregables. La existencia de una especificación no implica que su implementación esté terminada.

Para consultar el estado actualizado, revisa [Planificación](planificacion) y el backlog del MVP.

---

## 🚦 Bloqueos activos (decisiones abiertas)

| Decisión | Impacta a | Dueño | Semana |
|---|---|---|---|
| DEC-001 · Liquidación con recargos | 006, 007 | Producto + Tesorería | 1–2 |
| DEC-002 · Pagos de multas | 009 | Producto + Tesorería | 2 |
| DEC-006 · Recargos, periodicidades, calendario | 004, 005, 007 | Tesorería + Producto | 2 |
| DEC-007 · Cortes | 020 | Producto | 2 |
| DEC-008 · Habitantes | 003 | Producto | 2 |
| DEC-009 · Catálogo de multas | 001, 010 | Producto | 2 |
| DEC-010 · Personas externas | 001, 011 | Producto | 2 |
| DEC-011 · Bitácora | 025 | Producto + TI | 3 |
| DEC-012 · Reportes | 021 | Producto + Operaciones | 3 |
| DEC-013 · Documentos | 017 | Producto | 2 |

> Las decisiones **DEC-001, 002 y 006** son las que desbloquean la línea financiera (CUs 004–009).

---

## 🔐 Reglas transversales que no debes olvidar

- **Un usuario = un rol.** Si se necesitan dos roles, se crea un **rol combinado** (ej. "Tesorero-Secretario"). No hay multi-rol.
- **Todo permiso es explícito** (`modulo.accion`). Sin comodines ni jerarquías implícitas.
- **Habitante y persona externa no acceden al sistema.** Su estado de cuenta lo consultan admin/tesorero (CU-CR-021).
- **Un habitante = un solo comité** (estricto, sin excepciones) y **un solo cargo vigente por comité**. Historial conservado.
- **Plantillas documentales:** entran en vigor al guardarse; solo aplican a documentos nuevos.
- **AUTH-01:** contraseña mínimo 8 caracteres sin complejidad; bloqueo 3 intentos / 20 min (auditado); sesión expira 20 min; recuperación con token único 30 min y rate limit 5/h.
- **Roles plantilla** (Administrador, Tesorero, Secretario) son **punto de partida**; cada comunidad puede modificarlos o crear roles nuevos.
- **Permisos financieros del Secretario** son configurables por comunidad (no incluidos por defecto).

---

## 📐 Principios de trabajo

1. **Reglas de negocio explícitas:** ninguna regla financiera debe depender de suposiciones del desarrollador.
2. **Trazabilidad:** las operaciones relevantes deben conservar su historial y justificación cuando corresponda.
3. **Integridad financiera:** los registros, pagos, saldos y correcciones deben mantener consistencia.
4. **Cambios controlados:** las decisiones aprobadas deben conservarse y los cambios deben quedar documentados.
5. **Desarrollo incremental:** cada funcionalidad debe contar con alcance definido y criterios verificables.
6. **Evolución gradual:** preparar el sistema para múltiples comunidades sin introducir complejidad innecesaria en el MVP.

---

## 📚 Cómo utilizar esta Wiki

- Consulta los **requisitos** antes de implementar una funcionalidad.
- Revisa las **reglas de negocio** antes de definir su comportamiento técnico.
- Utiliza la **arquitectura** y los **contratos API** como referencia para implementar la integración.
- Verifica los **criterios de aceptación** y los **casos de prueba** antes de considerar una funcionalidad terminada.
- Registra las **decisiones nuevas** y sus motivos en la sección correspondiente.
- Si existe un **conflicto documental**, conserva la discrepancia como pendiente hasta recuperar o aprobar la decisión aplicable.

---

## 🗺️ Próximos pasos

| Semana | Acción |
|---|---|
| **Actual** | Cerrar DEC-001, 002, 006 (línea financiera). Desbloquean 004–009. |
| **Semana 2** | Cerrar DEC-007 a DEC-010 y DEC-013. Desbloquean fichas de 003, 017, 020. |
| **Semana 3** | Cerrar DEC-011 y DEC-012. Desbloquean 021, 025. |
| **En paralelo** | Fichas de CU-CR-022, 023, 001, 003 (plantilla RN+RNF+CA). |
| **Al cerrar semana 3** | Emitir **v0.6** con 17 decisiones cerradas y fichas de 6 CUs core. |

---

## 🔗 Repositorios y recursos

- Frontend: *[Añadir enlace al repositorio frontend]*
- Backend: *[Añadir enlace al repositorio backend]*
- Backlog del MVP: *[Añadir enlace a la herramienta o documento correspondiente]*
- Registro de decisiones: consultar la sección de [Decisiones](decisiones) de esta Wiki.

---

## 📋 Mantenimiento de la documentación

Esta Wiki debe mantenerse alineada con los requisitos aprobados, los contratos vigentes y la implementación real.

Cada cambio relevante debe indicar **qué se modificó**, **por qué se modificó** y **qué artefactos relacionados necesitan actualizarse**.

**Regla fundamental:** documentar una propuesta no equivale a aprobarla; aprobar un requisito no equivale a implementarlo; implementar una funcionalidad no equivale a validarla.