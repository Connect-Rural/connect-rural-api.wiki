# CU-CR-023 · Gestionar permisos, roles y usuarios internos

| Campo | Valor |
|---|---|
| **ID** | CU-CR-023 |
| **Nombre** | Gestionar permisos, roles y usuarios internos |
| **Estado** | Confirmado |
| **Prioridad** | Alta |
| **Release** | MVP-1 |
| **Actores** | Administrador (principal), Sistema |
| **Permisos** | `usuario.ver`, `usuario.gestionar`, `rol.ver`, `rol.gestionar`, `permiso.ver` |
| **Decisiones que lo afectan** | DEC-005 (cerrada), DEC-017 (cerrada) |

---

## 1. Propósito

Permitir que el administrador gestione el modelo de autorización del sistema mediante tres capas: catálogo de permisos atómicos, roles configurables y usuarios internos con un único rol asignado. Este CU es el núcleo de seguridad junto con CU-CR-022 y es transversal: define los permisos que validan todos los CUs protegidos.

---

## 2. Alcance

**Incluye:**
- Consulta del catálogo de permisos atómicos (solo lectura; los permisos se definen por sistema, no se crean desde UI).
- Creación, edición y desactivación de roles.
- Asignación de permisos del catálogo a un rol.
- Creación, edición y desactivación de usuarios internos.
- Asignación de un único rol por usuario.
- Cambio de rol de un usuario.
- Cierre de sesiones activas al desactivar un usuario.
- Auditoría de todos los cambios de seguridad.

**No incluye:**
- Autenticación, login, logout, recuperación de contraseña (vive en CU-CR-022).
- Creación de nuevos permisos atómicos (los define el equipo técnico; no son configurables desde UI).
- Asignación de cargos comunitarios (vive en CU-CR-019).
- Multi-rol: un usuario tiene exactamente un rol (RN-02, DEC-017).
- Auto-registro de usuarios; el administrador crea las cuentas.
- MFA — post-MVP.

---

## 3. Flujo principal

### 3.1 Gestión de roles

1. El administrador accede al módulo de roles.
2. El administrador crea un rol o edita uno existente.
3. El administrador asigna un nombre único al rol.
4. El administrador selecciona permisos atómicos del catálogo.
5. El sistema valida que el rol tenga al menos un permiso.
6. El sistema guarda el rol.
7. El sistema registra el cambio en auditoría.

### 3.2 Gestión de usuarios

1. El administrador accede al módulo de usuarios.
2. El administrador crea un usuario o edita uno existente.
3. El administrador asigna identificador único (correo) y datos básicos.
4. El administrador asigna un único rol activo.
5. El sistema valida que el usuario tenga exactamente un rol.
6. El sistema guarda el usuario.
7. El sistema registra el cambio en auditoría.

---

## 4. Diagrama de flujo

### 4.1 Gestión de roles

```mermaid
flowchart TD
    A([Admin accede a Roles]) --> B[Crear o editar rol]
    B --> C{¿Nombre único?}
    C -- No --> EX1[[EX-01: Nombre duplicado]]
    C -- Sí --> D[Seleccionar permisos del catálogo]
    D --> E{¿Todos los permisos existen?}
    E -- No --> EX7[[EX-07: Permiso inexistente]]
    E -- Sí --> F{¿Rol con al menos 1 permiso?}
    F -- No --> EX2[[EX-02: Rol vacío]]
    F -- Sí --> G{¿Es edición de rol con usuarios?}
    G -- Sí --> H[Guardar; aplica a usuarios del rol]
    G -- No --> I[Guardar rol]
    H --> J[Auditar cambio]
    I --> J
    J --> K([Fin])
    EX1 --> K
    EX2 --> K
    EX7 --> K
```

### 4.2 Gestión de usuarios

```mermaid
flowchart TD
    A([Admin accede a Usuarios]) --> B[Crear o editar usuario]
    B --> C{¿Email único?}
    C -- No --> EX10[[EX-10: Email duplicado]]
    C -- Sí --> D[Asignar rol]
    D --> E{¿Exactamente un rol activo?}
    E -- No --> EX3[[EX-03: Multi-rol / sin rol]]
    E -- Sí --> F{¿Rol existe y está activo?}
    F -- No --> EX4[[EX-04: Rol inactivo]]
    F -- Sí --> G{¿Desactivar último admin?}
    G -- Sí --> EX5[[EX-05: Último admin]]
    G -- No --> H{¿Desactivar usuario con sesiones?}
    H -- Sí --> EX9[[EX-09: Cierre de sesiones]]
    H -- No --> I[Guardar usuario]
    EX9 --> I
    I --> J[Auditar cambio]
    J --> K([Fin])
    EX10 --> K
    EX3 --> K
    EX4 --> K
    EX5 --> K
```

---

## 5. Excepciones y flujos alternativos

| ID | Tipo | Disparador | Manejo | Resultado |
|---|---|---|---|---|
| EX-01 | Excepción | Nombre de rol duplicado | Rechazar con mensaje "ya existe un rol con ese nombre"; no guardar | Rol no creado/actualizado |
| EX-02 | Excepción | Rol sin permisos al guardar | Rechazar con mensaje "el rol debe tener al menos un permiso"; no guardar | Rol no creado/actualizado |
| EX-03 | Excepción | Usuario con cero o más de un rol | Rechazar con mensaje "el usuario debe tener exactamente un rol"; no guardar | Usuario no creado/actualizado |
| EX-04 | Excepción | Rol inexistente o inactivo asignado a usuario | Rechazar con mensaje "rol no disponible"; no guardar | Usuario no creado/actualizado |
| EX-05 | Excepción | Desactivar al último usuario con rol Administrador activo | Rechazar con mensaje "debe existir al menos un administrador activo"; auditar intento | Usuario permanece activo |
| EX-06 | Excepción | Eliminar o desactivar rol con usuarios activos asignados | Rechazar con mensaje "reasigne o desactive los usuarios primero"; no eliminar | Rol permanece activo |
| EX-07 | Excepción | Asignar permiso inexistente o con formato inválido | Rechazar; auditar intento | Rol no actualizado |
| EX-08 | Excepción | Acción sin permiso RBAC | Denegar acceso al módulo o acción; auditar intento | Acción no ejecutada |
| EX-09 | Alternativo | Desactivar usuario con sesiones activas | Cerrar todas las sesiones del usuario; auditar; luego desactivar | Usuario desactivado; sesiones cerradas |
| EX-10 | Excepción | Email duplicado al crear usuario | Rechazar con mensaje "ya existe un usuario con ese correo"; no guardar | Usuario no creado |

---

## 6. Sub-escenarios

| Sub-escenario | Descripción breve |
|---|---|
| Consultar catálogo de permisos | Lectura del catálogo atómico `modulo.accion`; no editable desde UI. |
| Crear rol | Alta de rol con nombre único y al menos un permiso. |
| Editar rol | Modificación de nombre y permisos; aplica a usuarios del rol en su siguiente acción. |
| Desactivar rol | Marca como inactivo; rechazado si tiene usuarios activos (EX-06). |
| Crear usuario | Alta con email único y un rol activo. |
| Editar usuario | Modificación de datos y cambio de rol; rechazado si deja cero roles (EX-03). |
| Desactivar usuario | Cierra sesiones activas (EX-09); rechazado si es último admin (EX-05). |
| Asignar rol a usuario | Reemplaza el rol actual; solo un rol activo por usuario (RN-02). |

---

## 7. Reglas de negocio (RN)

### 7.1 Tabla de reglas

| ID | Regla | Respaldo |
|---|---|---|
| CU-CR-023-RN-01 | Todo permiso es atómico, con nomenclatura `modulo.accion`. Prohibido usar comodines (`*`) o jerarquías implícitas. | DEC-017 |
| CU-CR-023-RN-02 | Un usuario interno tiene exactamente un rol asignado. | DEC-017 |
| CU-CR-023-RN-03 | Un rol no puede quedar vacío de permisos. | DEC-017 |
| CU-CR-023-RN-04 | Un usuario sin rol activo asignado no puede iniciar sesión. | DEC-017 |
| CU-CR-023-RN-05 | Los roles son configurables por el administrador. Los roles Administrador, Tesorero y Secretario son plantillas iniciales modificables por cada comunidad. | DEC-017 |
| CU-CR-023-RN-06 | Los permisos financieros asignados a cada rol los define el administrador según las necesidades de su comunidad. | DEC-017 |
| CU-CR-023-RN-07 | Todo cambio en roles, permisos o asignaciones queda auditado con usuario autorizante, timestamp y estado anterior y posterior. | DEC-017 |
| CU-CR-023-RN-08 | El sistema no permite desactivar al último usuario con rol Administrador activo. | DEC-017 (salvaguarda derivada) |
| CU-CR-023-RN-09 | No se puede eliminar ni desactivar un rol que tenga usuarios activos asignados; primero deben reasignarse o desactivarse. | DEC-017 (integridad derivada) |
| CU-CR-023-RN-10 | Un usuario desactivado no puede iniciar sesión; al desactivarse, se cierran todas sus sesiones activas. | DEC-017 (derivada de RN-04) |
| CU-CR-023-RN-11 | El identificador de un usuario (correo) es único en el sistema. | DEC-017 (integridad derivada) |
| CU-CR-023-RN-12 | El nombre de un rol es único en el sistema. | DEC-017 (integridad derivada) |

**Nota:** las reglas RN-08 a RN-12 no están explícitas en DEC-017 pero se derivan de ella como salvaguardas necesarias para que el modelo RBAC sea coherente. Se documentan aquí para que QA las verifique; si producto prefiere eliminarlas, se deben reemplazar por un mecanismo equivalente.

### 7.2 Pendiente de decisión

Ninguno. Todas las RN están respaldadas por DEC-017 y sus derivaciones necesarias.

---

## 8. Requisitos no funcionales (RNF)

| ID | Categoría | Requisito |
|---|---|---|
| CU-CR-023-RNF-01 | Seguridad | Toda acción requiere sesión activa y permiso RBAC explícito; el backend valida el permiso en cada endpoint. |
| CU-CR-023-RNF-02 | Auditoría | Todos los eventos de gestión (crear/editar/desactivar rol, crear/editar/desactivar usuario, asignar rol, intentos denegados) se registran en bitácora con logging estructurado. |
| CU-CR-023-RNF-03 | Integridad | Las operaciones de asignación de rol y cambio de permisos son transaccionales: si falla la auditoría, se revierte el cambio. |
| CU-CR-023-RNF-04 | Rendimiento | La consulta del catálogo de permisos responde en p95 < 1 s. |
| CU-CR-023-RNF-05 | Usabilidad | El formulario de gestión de roles presenta los permisos agrupados por módulo, con selección múltiple. |
| CU-CR-023-RNF-06 | Seguridad | Los cambios de permisos se aplican a las siguientes peticiones del usuario afectado; las sesiones activas mantienen permisos hasta su siguiente validación. |

---

## 9. Criterios de aceptación (CA)

### 9.1 Tabla de criterios

| ID | Criterio | Verifica | Verificable por |
|---|---|---|---|
| CU-CR-023-CA-01 | Dado un administrador con permiso `rol.gestionar`, cuando crea un rol con nombre único y al menos un permiso válido, entonces el rol queda registrado y el evento es auditado. | RN-01, RN-05, RN-07 | QA |
| CU-CR-023-CA-02 | Dado un administrador con permiso `usuario.gestionar`, cuando crea un usuario con correo único y un rol activo, entonces el usuario queda registrado y el evento es auditado. | RN-02, RN-07, RN-11 | QA |
| CU-CR-023-CA-03 | Dado un intento de guardar un rol sin permisos, cuando se confirma, entonces el sistema rechaza con mensaje "el rol debe tener al menos un permiso" y no guarda. | RN-03, EX-02 | QA |
| CU-CR-023-CA-04 | Dado un usuario con un rol asignado, cuando se intenta asignar un segundo rol, entonces el sistema rechaza con mensaje de un solo rol y no guarda. | RN-02, EX-03 | QA |
| CU-CR-023-CA-05 | Dado un intento de crear un rol con un nombre ya existente, cuando se confirma, entonces el sistema rechaza con mensaje "ya existe un rol con ese nombre". | RN-12, EX-01 | QA |
| CU-CR-023-CA-06 | Dado un intento de asignar a un usuario un rol inactivo o inexistente, cuando se confirma, entonces el sistema rechaza con mensaje "rol no disponible". | EX-04 | QA |
| CU-CR-023-CA-07 | Dado que existe un solo usuario activo con rol Administrador, cuando se intenta desactivarlo, entonces el sistema rechaza con mensaje "debe existir al menos un administrador activo" y audita el intento. | RN-08, EX-05 | QA |
| CU-CR-023-CA-08 | Dado un rol con usuarios activos asignados, cuando se intenta desactivarlo, entonces el sistema rechaza con mensaje que indique reasignar o desactivar usuarios primero. | RN-09, EX-06 | QA |
| CU-CR-023-CA-09 | Dado un intento de asignar a un rol un permiso inexistente o con formato inválido (ej. con comodín), cuando se confirma, entonces el sistema rechaza y audita el intento. | RN-01, EX-07 | QA |
| CU-CR-023-CA-10 | Dado un usuario sin permiso `rol.gestionar`, cuando intenta acceder al módulo de roles, entonces el sistema deniega el acceso y audita el intento. | EX-08 | QA |
| CU-CR-023-CA-11 | Dado un usuario con sesiones activas, cuando el administrador lo desactiva, entonces todas las sesiones del usuario son cerradas y el evento es auditado. | RN-10, EX-09 | QA |
| CU-CR-023-CA-12 | Dado cualquier cambio en rol o usuario, cuando se consulta la bitácora, entonces se registra con usuario autorizante, timestamp, acción y estado anterior/posterior. | RN-07, RNF-02 | QA |
| CU-CR-023-CA-13 | Dado un usuario desactivado, cuando intenta iniciar sesión en CU-CR-022, entonces el acceso es denegado. | RN-04, RN-10 | QA |
| CU-CR-023-CA-14 | Dado el sistema recién instalado, cuando el administrador consulta roles, entonces existen las plantillas Administrador, Tesorero y Secretario con sus permisos base. | RN-05 | QA |
| CU-CR-023-CA-15 | Dado un administrador que ajusta permisos financieros en el rol Secretario, cuando un secretario intenta una acción financiera no autorizada, entonces el sistema la deniega. | RN-06 | QA |
| CU-CR-023-CA-16 | Dado un intento de crear un usuario con un correo ya registrado, cuando se confirma, entonces el sistema rechaza con mensaje "ya existe un usuario con ese correo". | RN-11, EX-10 | QA |
| CU-CR-023-CA-17 | Dado un administrador con permiso `permiso.ver`, cuando consulta el catálogo de permisos, entonces ve los permisos agrupados por módulo y no puede editarlos. | RN-01 | QA |
| CU-CR-023-CA-18 | Dado un administrador con permiso `usuario.ver` o `rol.ver`, cuando consulta usuarios o roles, entonces ve la información sin poder modificar. | Autorización | QA |

### 9.2 Cobertura mínima

| Elemento a cubrir | Estado |
|---|---|
| Flujo principal roles | CA-01 ✅ |
| Flujo principal usuarios | CA-02 ✅ |
| Cada RN (01–12) | CA-01, 02, 03, 04, 05, 07, 08, 09, 11, 13, 16, 17 ✅ |
| Cada EX (01–10) | CA-03 a CA-11, CA-16 ✅ |
| Permisos críticos | CA-10, CA-17, CA-18 ✅ |

---

## 10. Dependencias

| Antecedente | Tipo | Qué verifica QA |
|---|---|---|
| CU-CR-022 | Prerrequisito de control | Solo usuarios autenticados acceden al módulo; sesión activa requerida. |
| CU-CR-022 | Consulta/consumo | El login de CU-CR-022 consulta la existencia de rol activo (RN-04). |
| CU-CR-025 | Transversal (CU auditable) | Todos los eventos de gestión (crear/editar/desactivar rol y usuario, asignaciones, denegaciones) se registran en bitácora. |
| Todos los CUs protegidos | Transversal (autorización) | Cada acción de los CUs protegidos consulta el permiso RBAC del rol asignado al usuario. |

---

## 11. Permisos y autorización

| Acción | Permiso requerido |
|---|---|
| Consultar catálogo de permisos | `permiso.ver` |
| Consultar roles | `rol.ver` |
| Crear/editar/desactivar roles | `rol.gestionar` |
| Asignar permisos a un rol | `rol.gestionar` |
| Consultar usuarios | `usuario.ver` |
| Crear/editar/desactivar usuarios | `usuario.gestionar` |
| Asignar rol a usuario | `usuario.gestionar` |
| Asignarse rol a sí mismo | ❌ No permitido (protección contra autobloqueo) |

**Recordatorio:** un usuario = un rol; los permisos efectivos son los del rol asignado. Ver [Modelo RBAC](../../rbac/README.md).

---

## 12. Auditoría

| Evento | Datos registrados |
|---|---|
| Creación de rol | Usuario autorizante, nombre de rol, permisos asignados, timestamp, estado=éxito |
| Edición de rol | Usuario autorizante, nombre de rol, permisos previos y nuevos, timestamp |
| Desactivación de rol | Usuario autorizante, nombre de rol, timestamp |
| Creación de usuario | Usuario autorizante, email del nuevo usuario, rol asignado, timestamp |
| Edición de usuario | Usuario autorizante, email, cambios realizados, timestamp |
| Cambio de rol de usuario | Usuario autorizante, email afectado, rol anterior y nuevo, timestamp |
| Desactivación de usuario | Usuario autorizante, email, timestamp, sesiones cerradas |
| Intento denegado por falta de permiso | Usuario que intenta, permiso requerido, recurso, IP, timestamp |
| Intento denegado por regla de salvaguarda | Usuario autorizante, acción intentada, motivo (último admin / rol con usuarios) |
| Asignación de permiso inválido | Usuario autorizante, permiso intentado, timestamp |
| Cierre de sesiones por desactivación | Usuario afectado, timestamp, sesiones cerradas |

---

## 13. Pendientes

Ninguno. Todas las decisiones que afectan este CU están cerradas (DEC-005, DEC-017).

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
- [CU-CR-022 — Autenticación y sesiones](./CU-CR-022.md)
- [CU-CR-025 — Bitácora de auditoría](./CU-CR-025.md)