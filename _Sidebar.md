# 🏠 CONNECT RURAL(Home)

---

## 🧭 Producto(01-producto)
- [Visión y objetivo](01-producto/vision-objetivo)
- [Alcance del MVP](01-producto/alcance-mvp)
- [Glosario del dominio](01-producto/glosario)
- [Actores y modelo de acceso](01-producto/actores-acceso)
- **Módulos funcionales**
  - [Cooperaciones](01-producto/modulos/cooperaciones)
  - [Obligaciones y pagos](01-producto/modulos/obligaciones-pagos)
  - [Multas y recargos](01-producto/modulos/multas-recargos)
  - [Gastos y reembolsos](01-producto/modulos/gastos-reembolsos)
  - [Cortes y entrega](01-producto/modulos/cortes)
- **Catálogo de casos de uso**
  - [Tabla maestra](01-producto/catalogo-cus/tabla-maestra)
  - [Sub-escenarios](01-producto/catalogo-cus/sub-escenarios)
  - [Reglas conocidas](01-producto/catalogo-cus/reglas-conocidas)
  - [Pendientes de definición](01-producto/catalogo-cus/pendientes)
  - [Plantilla de ficha](01-producto/catalogo-cus/plantilla-ficha)
  - [Fichas core](01-producto/catalogo-cus/fichas/README)
    - [CU-CR-022 · Autenticación](01-producto/catalogo-cus/fichas/cu-cr-022)
    - [CU-CR-023 · Permisos, roles y usuarios](01-producto/catalogo-cus/fichas/cu-cr-023)
    - [CU-CR-001 · Configuración y catálogos](01-producto/catalogo-cus/fichas/cu-cr-001)
    - [CU-CR-003 · Habitantes](01-producto/catalogo-cus/fichas/cu-cr-003)
- [Fuera del MVP](01-producto/fuera-mvp)
- [Trazabilidad de producto](01-producto/trazabilidad)

---

## 📏 Reglas de negocio
- [Reglas financieras](02-reglas-negocio/financieras)
- [Integridad y trazabilidad](02-reglas-negocio/integridad-trazabilidad)
- [Comités y cargos (DEC-014)](02-reglas-negocio/comites-cargos)
- [Plantillas documentales (DEC-015)](02-reglas-negocio/plantillas)
- [Autenticación AUTH-01 (DEC-016)](02-reglas-negocio/autenticacion)
- [Reglas RBAC (DEC-017)](02-reglas-negocio/rbac)

---

## 🧠 Decisiones
- [Cómo se registra una decisión](03-decisiones/plantilla)
- **Cerradas (semana 1 · 7)**
  - [DEC-003 · Alcance](03-decisiones/cerradas/dec-003)
  - [DEC-004/016 · AUTH-01](03-decisiones/cerradas/dec-016)
  - [DEC-005/017 · RBAC](03-decisiones/cerradas/dec-017)
  - [DEC-014 · Comités y cargos](03-decisiones/cerradas/dec-014)
  - [DEC-015 · Plantillas documentales](03-decisiones/cerradas/dec-015)
- **Abiertas (semana 2–3 · 10)**
  - [DEC-001 · Liquidación con recargos](03-decisiones/abiertas/dec-001)
  - [DEC-002 · Pagos de multas](03-decisiones/abiertas/dec-002)
  - [DEC-006 · Recargos y periodicidades](03-decisiones/abiertas/dec-006)
  - [DEC-007 · Cortes](03-decisiones/abiertas/dec-007)
  - [DEC-008 · Habitantes](03-decisiones/abiertas/dec-008)
  - [DEC-009 · Catálogo de multas](03-decisiones/abiertas/dec-009)
  - [DEC-010 · Personas externas](03-decisiones/abiertas/dec-010)
  - [DEC-011 · Bitácora](03-decisiones/abiertas/dec-011)
  - [DEC-012 · Reportes](03-decisiones/abiertas/dec-012)
  - [DEC-013 · Documentos](03-decisiones/abiertas/dec-013)
- [Decisiones por área](03-decisiones/por-area)

---

## 🔐 Seguridad y RBAC
- [Modelo de 3 capas](04-seguridad-rbac/modelo-3-capas)
- [Catálogo de permisos atómicos](04-seguridad-rbac/catalogo-permisos)
- [Roles plantilla](04-seguridad-rbac/roles-plantilla)
- [Reglas RBAC](04-seguridad-rbac/reglas)
- [Casuística: rol combinado](04-seguridad-rbac/rol-combinado)
- [AUTH-01 (DEC-016)](04-seguridad-rbac/auth-01)

---

## 🏗️ Arquitectura
- [Visión general](05-arquitectura/vision-general)
- [Componentes y responsabilidades](05-arquitectura/componentes)
- [Integración frontend ↔ backend](05-arquitectura/integracion)
- [Seguridad y modelo RBAC](05-arquitectura/seguridad)
- [Decisiones técnicas (ADR)](05-arquitectura/adr)

---

## 🗄️ Datos
- [Modelo relacional](06-datos/modelo-relacional)
- [Entidades y relaciones](06-datos/entidades-relaciones)
- [Integridad y restricciones](06-datos/integridad)
- [Diccionario de datos](06-datos/diccionario)

---

## 🔌 API
- [Convenciones y contratos](07-api/convenciones)
- [Endpoints por módulo](07-api/endpoints)
- [Permisos por endpoint](07-api/permisos)
- [Errores y códigos](07-api/errores)

---

## 💻 Desarrollo
- [Instalación y configuración](08-desarrollo/instalacion)
- [Convenciones de código](08-desarrollo/convenciones)
- [Estructura de repositorios](08-desarrollo/repositorios)
- [Flujo de ramas y PRs](08-desarrollo/flujo-ramas)
- [Referencia tecnológica](08-desarrollo/referencia-tecnologica)

---

## 🧪 QA
- [Estrategia de pruebas](09-qa/estrategia)
- [Notas QA por CU](09-qa/notas-por-cu)
- [Matriz de trazabilidad](09-qa/matriz-trazabilidad)
- [Checklist RBAC](09-qa/checklist-rbac)
- [Checklist AUTH-01](09-qa/checklist-auth-01)
- [Evidencias y validación](09-qa/evidencias)

---

## 📅 Planificación
- [Backlog del MVP-1](10-planificacion/backlog)
- [Matriz de dependencias](10-planificacion/dependencias)
- [Hitos y releases](10-planificacion/hitos)
- [Bloqueos activos](10-planificacion/bloqueos)
- [Candidatos a MVP-2](10-planificacion/candidatos-mvp-2)
- [Estado del proyecto](10-planificacion/estado)

---

## 📝 Registro de cambios
- [Historial de versiones](11-changelog/historial)
- [Changelog por área](11-changelog/por-area)

---

## 🔗 Recursos
- [Frontend (repo)](https://github.com/)
- [Backend (repo)](https://github.com/)
- [Backlog del MVP](https://)