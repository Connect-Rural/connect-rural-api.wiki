

**Versión:** 1.0 · Documento de referencia  
**Fecha:** 21/11/2026  
**Estado:** Aprobado (DEC-005, DEC-017)  
**Aplica a:** Todos los CUs protegidos del MVP

---

## 1. Propósito

Este documento define el modelo de control de acceso basado en roles (RBAC) de CONNECT RURAL. Establece las tres capas del modelo, el catálogo de permisos atómicos, los roles plantilla, las reglas de asignación y las restricciones de integridad que garantizan la coherencia del sistema de autorización.

Es el documento de referencia para:
- **Producto:** al definir qué puede hacer cada rol en cada CU.
- **Desarrollo:** al implementar la validación de permisos en cada endpoint.
- **QA:** al construir los casos de prueba de autorización (acceso permitido y denegado).
- **Operaciones:** al administrar usuarios y roles en producción.

---

## 2. Modelo de tres capas

```
┌─────────────────────────────────────────────────────────────┐
│  CAPA 1 — PERMISO (atómico)                                  │
│  Unidad indivisible de autorización.                         │
│  Nomenclatura: modulo.accion                                 │
│  Ejemplo: pago_coop.registrar                                │
│  Definido por: sistema (no editable desde UI)                │
└─────────────────────────────────────────────────────────────┘
                            │
                            │ se agrupan en
                            ▼
┌─────────────────────────────────────────────────────────────┐
│  CAPA 2 — ROL (configurable)                                 │
│  Conjunto de permisos con un nombre único.                   │
│  Ejemplo: "Tesorero", "Secretario", "Tesorero-Secretario"   │
│  Definido por: administrador                                 │
└─────────────────────────────────────────────────────────────┘
                            │
                            │ se asignan a
                            ▼
┌─────────────────────────────────────────────────────────────┐
│  CAPA 3 — USUARIO (con login)                                │
│  Cuenta con credenciales. Tiene UN solo rol.                 │
│  Ejemplo: maria@comunidad.org → Rol: Tesorero                │
│  Definido por: administrador                                 │
└─────────────────────────────────────────────────────────────┘
```

### 2.1 Principios del modelo

| Principio | Descripción |
|---|---|
| **Atomicidad** | Cada permiso es una unidad indivisible. No hay permisos compuestos ni jerarquías. |
| **Explicititud** | Todo permiso debe estar declarado explícitamente. Prohibidos los comodines (`*`). |
| **Unicidad de rol** | Un usuario tiene exactamente un rol. No hay multi-rol. |
| **Configurabilidad** | Los roles son configurables por el administrador de cada comunidad. |
| **Trazabilidad** | Todo cambio en permisos, roles o asignaciones queda auditado. |
| **Mínimo privilegio** | Cada rol recibe solo los permisos necesarios para su función. |
| **Separación cargo/rol** | El cargo comunitario (presidente, vocal, etc.) no otorga acceso automático al sistema. El acceso se otorga mediante rol asignado a usuario. |

### 2.2 Relación con cargos comunitarios

| Concepto | Qué es | Quién lo asigna | Otorga acceso |
|---|---|---|---|
| **Cargo** | Posición comunitaria: presidente, tesorero, vocal, fiscal, etc. | Se asigna al habitante en CU-CR-019 | ❌ No automáticamente |
| **Rol** | Conjunto de permisos del sistema. | Se asigna al usuario en CU-CR-023 | ✅ Sí |

**Regla:** un habitante con cargo "Tesorero" **no** tiene acceso al sistema. Para que acceda, el administrador debe:
1. Crear un **usuario** con sus credenciales.
2. Asignarle el **rol** correspondiente (ej. "Tesorero").

Esto evita el error de dar acceso por el solo hecho de tener un cargo.

---

## 3. Catálogo de permisos atómicos

### 3.1 Convención de nomenclatura

```
modulo.accion

Donde:
- modulo: dominio funcional en snake_case
- accion: verbo en infinitivo
```

**Reglas:**
- Prohibido usar comodines (`*`).
- Prohibido usar jerarquías implícitas (`modulo.*`).
- Cada permiso debe ser verificable de forma binaria (se tiene o no se tiene).
- Los nombres son estables: no se renombran una vez en producción (se deprecan y se crean nuevos).

### 3.2 Catálogo completo

#### Módulo: comunidad

| Permiso | Descripción |
|---|---|
| `comunidad.ver` | Consultar configuración de la comunidad |
| `comunidad.editar` | Editar parámetros comunitarios |

#### Módulo: catalogo

| Permiso | Descripción |
|---|---|
| `catalogo.ver` | Consultar catálogos operativos |
| `catalogo.editar` | Crear/editar catálogos (cooperación, multa, gasto, documento) |

#### Módulo: habitante

| Permiso | Descripción |
|---|---|
| `habitante.ver` | Consultar habitantes |
| `habitante.crear` | Registrar habitante |
| `habitante.editar` | Editar habitante |
| `habitante.baja` | Dar de baja / reactivar habitante |

#### Módulo: persona_externa

| Permiso | Descripción |
|---|---|
| `persona_externa.ver` | Consultar personas externas |
| `persona_externa.crear` | Registrar persona externa |
| `persona_externa.editar` | Editar / dar de baja persona externa |

#### Módulo: cooperacion

| Permiso | Descripción |
|---|---|
| `cooperacion.ver` | Consultar cooperaciones |
| `cooperacion.editar` | Crear/editar cooperaciones |

#### Módulo: obligacion

| Permiso | Descripción |
|---|---|
| `obligacion.ver` | Consultar obligaciones |
| `obligacion.generar` | Generar obligaciones del período |
| `obligacion.ajustar` | Ajustar / revisar obligaciones |
| `obligacion.cancelar` | Cancelar obligación |

#### Módulo: pago_coop

| Permiso | Descripción |
|---|---|
| `pago_coop.ver` | Consultar pagos de cooperación |
| `pago_coop.registrar` | Registrar pago o anticipo |

#### Módulo: recargo

| Permiso | Descripción |
|---|---|
| `recargo.ver` | Consultar recargos |
| `recargo.calcular` | Calcular recargos |
| `recargo.ajustar` | Ajustar recargo manualmente |
| `recargo.condonar` | Condonar recargo |

#### Módulo: multa

| Permiso | Descripción |
|---|---|
| `multa.ver` | Consultar multas |
| `multa.crear` | Registrar multa |
| `multa.editar` | Editar multa |
| `multa.cancelar` | Cancelar multa |

#### Módulo: pago_multa

| Permiso | Descripción |
|---|---|
| `pago_multa.ver` | Consultar pagos de multa |
| `pago_multa.registrar` | Registrar pago de multa |

#### Módulo: gasto

| Permiso | Descripción |
|---|---|
| `gasto.ver` | Consultar gastos |
| `gasto.crear` | Registrar gasto |
| `gasto.editar` | Editar gasto |
| `gasto.cancelar` | Cancelar gasto con justificación |

#### Módulo: pago_gasto

| Permiso | Descripción |
|---|---|
| `pago_gasto.ver` | Consultar pagos de gasto |
| `pago_gasto.registrar` | Registrar pago de gasto |

#### Módulo: gasto_extra

| Permiso | Descripción |
|---|---|
| `correccion.registrar` | Registrar corrección de gasto |
| `reembolso.registrar` | Registrar reembolso |

#### Módulo: reunion

| Permiso | Descripción |
|---|---|
| `reunion.ver` | Consultar reuniones |
| `reunion.gestionar` | Convocar, registrar asistentes y acuerdos |

#### Módulo: documento

| Permiso | Descripción |
|---|---|
| `documento.ver` | Consultar documentos |
| `documento.emitir` | Emitir documento |

#### Módulo: plantilla

| Permiso | Descripción |
|---|---|
| `plantilla.ver` | Consultar plantillas |
| `plantilla.editar` | Crear/editar plantillas |

#### Módulo: comite

| Permiso | Descripción |
|---|---|
| `comite.ver` | Consultar comités |
| `comite.editar` | Crear/editar comités |

#### Módulo: cargo

| Permiso | Descripción |
|---|---|
| `cargo.ver` | Consultar cargos |
| `cargo.asignar` | Asignar cargo a habitante |

#### Módulo: corte

| Permiso | Descripción |
|---|---|
| `corte.ver` | Consultar cortes |
| `corte.generar` | Generar corte |
| `corte.revisar` | Revisar corte |
| `corte.cerrar` | Cerrar corte |
| `corte.reabrir` | Reabrir corte |
| `corte.aceptar` | Aceptar formalmente corte |

#### Módulo: reporte

| Permiso | Descripción |
|---|---|
| `reporte.ver` | Consultar reportes |
| `reporte.exportar` | Exportar reportes |

#### Módulo: bitacora

| Permiso | Descripción |
|---|---|
| `bitacora.ver` | Consultar bitácora |
| `bitacora.exportar` | Exportar bitácora |

#### Módulo: usuario

| Permiso | Descripción |
|---|---|
| `usuario.ver` | Consultar usuarios internos |
| `usuario.gestionar` | Crear/editar/desactivar usuarios |

#### Módulo: rol

| Permiso | Descripción |
|---|---|
| `rol.ver` | Consultar roles |
| `rol.gestionar` | Crear/editar roles y asignar permisos |

#### Módulo: permiso

| Permiso | Descripción |
|---|---|
| `permiso.ver` | Consultar catálogo de permisos |

### 3.3 Resumen

| Métrica | Valor |
|---|---|
| Módulos | 24 |
| Permisos atómicos | 56 |

---

## 4. Roles plantilla

Los roles plantilla son **puntos de partida configurables**. Cada comunidad puede modificarlos o crear roles nuevos según sus necesidades.

### 4.1 Rol: Administrador

**Descripción:** acceso total a la configuración y administración del sistema.

| Módulo | Permisos |
|---|---|
| comunidad | `comunidad.ver`, `comunidad.editar` |
| catalogo | `catalogo.ver`, `catalogo.editar` |
| habitante | `habitante.ver`, `habitante.crear`, `habitante.editar`, `habitante.baja` |
| persona_externa | `persona_externa.ver`, `persona_externa.crear`, `persona_externa.editar` |
| cooperacion | `cooperacion.ver`, `cooperacion.editar` |
| obligacion | `obligacion.ver`, `obligacion.generar`, `obligacion.ajustar`, `obligacion.cancelar` |
| pago_coop | `pago_coop.ver` |
| recargo | `recargo.ver`, `recargo.ajustar`, `recargo.condonar` |
| multa | `multa.ver`, `multa.editar`, `multa.cancelar` |
| pago_multa | `pago_multa.ver` |
| gasto | `gasto.ver`, `gasto.cancelar` |
| pago_gasto | `pago_gasto.ver` |
| gasto_extra | `correccion.registrar`, `reembolso.registrar` |
| reunion | `reunion.ver`, `reunion.gestionar` |
| documento | `documento.ver`, `documento.emitir` |
| plantilla | `plantilla.ver`, `plantilla.editar` |
| comite | `comite.ver`, `comite.editar` |
| cargo | `cargo.ver`, `cargo.asignar` |
| corte | `corte.ver`, `corte.cerrar`, `corte.reabrir`, `corte.aceptar` |
| reporte | `reporte.ver`, `reporte.exportar` |
| bitacora | `bitacora.ver`, `bitacora.exportar` |
| usuario | `usuario.ver`, `usuario.gestionar` |
| rol | `rol.ver`, `rol.gestionar` |
| permiso | `permiso.ver` |

**Nota:** el administrador **no registra pagos** (solo tesorero). Sí puede consultar, cancelar y condonar.

### 4.2 Rol: Tesorero

**Descripción:** responsable de la operación financiera de la comunidad.

| Módulo | Permisos |
|---|---|
| cooperacion | `cooperacion.ver`, `cooperacion.editar` |
| obligacion | `obligacion.ver`, `obligacion.generar`, `obligacion.ajustar` |
| pago_coop | `pago_coop.ver`, `pago_coop.registrar` |
| recargo | `recargo.ver`, `recargo.calcular` |
| multa | `multa.ver`, `multa.crear` |
| pago_multa | `pago_multa.ver`, `pago_multa.registrar` |
| gasto | `gasto.ver`, `gasto.crear`, `gasto.editar` |
| pago_gasto | `pago_gasto.ver`, `pago_gasto.registrar` |
| gasto_extra | `correccion.registrar`, `reembolso.registrar` |
| corte | `corte.ver`, `corte.generar`, `corte.revisar` |
| reporte | `reporte.ver`, `reporte.exportar` |
| bitacora | `bitacora.ver` |
| documento | `documento.ver`, `documento.emitir` |
| plantilla | `plantilla.ver` |
| habitante | `habitante.ver` |
| persona_externa | `persona_externa.ver` |

**Nota:** el tesorero genera y revisa cortes, pero **no los cierra** ni los reabre (eso es del administrador).

### 4.3 Rol: Secretario

**Descripción:** responsable de la gestión administrativa: habitantes, reuniones y documentos no financieros.

| Módulo | Permisos |
|---|---|
| habitante | `habitante.ver`, `habitante.crear`, `habitante.editar`, `habitante.baja` |
| persona_externa | `persona_externa.ver`, `persona_externa.crear`, `persona_externa.editar` |
| comite | `comite.ver` |
| cargo | `cargo.ver`, `cargo.asignar` |
| reunion | `reunion.ver`, `reunion.gestionar` |
| documento | `documento.ver`, `documento.emitir` |
| plantilla | `plantilla.ver` |
| reporte | `reporte.ver` |

**Nota:** la plantilla inicial del secretario **no incluye permisos financieros**. Si una comunidad necesita que el secretario vea información financiera (solo lectura), el administrador le agrega los permisos `*.ver` correspondientes o crea un rol personalizado.

---

## 5. Reglas de negocio del modelo RBAC

| ID | Regla | Respaldo |
|---|---|---|
| RBAC-RN-01 | Todo permiso es atómico, con nomenclatura `modulo.accion`. Prohibido usar comodines (`*`) o jerarquías implícitas. | DEC-017 |
| RBAC-RN-02 | Un usuario interno tiene exactamente un rol asignado. | DEC-017 |
| RBAC-RN-03 | Un rol no puede quedar vacío de permisos. | DEC-017 |
| RBAC-RN-04 | Un usuario sin rol activo asignado no puede iniciar sesión. | DEC-017 |
| RBAC-RN-05 | Los roles son configurables por el administrador. Los roles Administrador, Tesorero y Secretario son plantillas iniciales modificables. | DEC-017 |
| RBAC-RN-06 | Los permisos financieros asignados a cada rol los define el administrador según las necesidades de su comunidad. | DEC-017 |
| RBAC-RN-07 | Todo cambio en roles, permisos o asignaciones queda auditado con usuario autorizante, timestamp y estado anterior y posterior. | DEC-017 |
| RBAC-RN-08 | El sistema no permite desactivar al último usuario con rol Administrador activo. | Salvaguarda derivada |
| RBAC-RN-09 | No se puede eliminar ni desactivar un rol que tenga usuarios activos asignados; primero deben reasignarse o desactivarse. | Salvaguarda derivada |
| RBAC-RN-10 | Un usuario desactivado no puede iniciar sesión; al desactivarse, se cierran todas sus sesiones activas. | Derivada de RBAC-RN-04 |
| RBAC-RN-11 | El identificador de un usuario (correo) es único en el sistema. | Salvaguarda derivada |
| RBAC-RN-12 | El nombre de un rol es único en el sistema. | Salvaguarda derivada |
| RBAC-RN-13 | Un usuario no puede modificar su propio rol ni asignarse permisos a sí mismo. | Salvaguarda derivada (protección contra autobloqueo) |
| RBAC-RN-14 | Los cambios de permisos se aplican a las siguientes peticiones del usuario afectado. Las sesiones activas mantienen permisos hasta su siguiente validación. | DEC-017 |

---

## 6. Casuísticas especiales

### 6.1 Usuario que necesita permisos combinados

**Escenario:** en una comunidad pequeña, la misma persona es tesorero y secretario.

**Solución:** el administrador **crea un rol combinado** (ej. "Tesorero-Secretario") con la unión de permisos de ambos roles y se lo asigna al usuario.

**No se permite:** apilar dos roles a un mismo usuario (RBAC-RN-02).

**Ejemplo:**

| Rol combinado | Permisos |
|---|---|
| Tesorero-Secretario | `cooperacion.*`, `obligacion.*`, `pago_coop.*`, `recargo.*`, `multa.*`, `pago_multa.*`, `gasto.*`, `pago_gasto.*`, `corte.ver`, `corte.generar`, `corte.revisar`, `habitante.*`, `persona_externa.*`, `reunion.*`, `documento.*`, `plantilla.ver`, `reporte.ver` |

### 6.2 Usuario que cambia de función

**Escenario:** un tesorero deja el cargo y asume como secretario.

**Solución:**
1. El administrador crea un nuevo usuario con el correo del nuevo tesorero y le asigna el rol Tesorero.
2. El administrador desactiva al usuario anterior (cierra sesiones).
3. El usuario anterior queda inactivo con historial conservado.

**No se permite:** reutilizar la cuenta del usuario anterior para la nueva función (rompe la trazabilidad).

### 6.3 Habitante con cargo comunitario

**Escenario:** María es tesorera de la comunidad pero no tiene acceso al sistema.

**Solución:**
1. María se registra como **habitante** en CU-CR-003.
2. En CU-CR-019 se le asigna el **cargo** "Tesorero" (informativo).
3. Si María debe acceder al sistema, el administrador crea un **usuario** con su correo en CU-CR-023 y le asigna el **rol** "Tesorero".

**Resultado:** María tiene cargo "Tesorero" (visible en el organigrama) y rol "Tesorero" (con permisos). Ambos son independientes; uno no implica el otro.

### 6.4 Comunidad con un solo administrador

**Escenario:** la comunidad tiene un único administrador que también es el presidente.

**Protección:** RBAC-RN-08 impide desactivar al último administrador activo. Si el administrador se va, debe nombrar uno nuevo antes de desactivarse.

### 6.5 Cambio de rol con sesión activa

**Escenario:** el administrador cambia el rol de un usuario que tiene sesión activa.

**Comportamiento:** el cambio se aplica en la siguiente petición del usuario. La sesión activa mantiene los permisos anteriores hasta su siguiente validación (RBAC-RN-14).

**Razón:** evita el corte abrupto de la sesión y permite que el usuario termine su trabajo en curso. Si se requiere corte inmediato, el administrador puede desactivar y reactivar al usuario (cierra sesión).

---

## 7. Modelo de datos (referencia para desarrollo)

> Esta sección es **referencia técnica**, no parte de la especificación funcional. Los nombres de tablas y columnas son sugeridos y pueden ajustarse según el stack.

### 7.1 Tablas principales

```
permisos
  - id (PK)
  - codigo (UNIQUE) — "modulo.accion"
  - modulo — "pago_coop"
  - accion — "registrar"
  - descripcion
  - activo (bool)

roles
  - id (PK)
  - nombre (UNIQUE)
  - descripcion
  - activo (bool)
  - es_plantilla (bool) — true para Administrador/Tesorero/Secretario
  - creado_en
  - creado_por (FK usuarios)
  - actualizado_en
  - actualizado_por (FK usuarios)

roles_permisos (N:M)
  - rol_id (FK roles)
  - permiso_id (FK permisos)
  - PK compuesta (rol_id, permiso_id)

usuarios
  - id (PK)
  - email (UNIQUE)
  - password_hash
  - nombre
  - rol_id (FK roles, NOT NULL)
  - activo (bool)
  - creado_en
  - creado_por (FK usuarios)
  - actualizado_en
  - actualizado_por (FK usuarios)
```

### 7.2 Restricciones de integridad

| Restricción | Implementación |
|---|---|
| Un usuario = un rol | `usuarios.rol_id` es FK NOT NULL (un solo valor) |
| Rol no vacío | Trigger o validación en aplicación: `COUNT(roles_permisos) >= 1` al activar rol |
| Email único | UNIQUE index en `usuarios.email` |
| Nombre de rol único | UNIQUE index en `roles.nombre` |
| Último admin | Validación en aplicación al desactivar usuario: `COUNT(usuarios WHERE rol.es_plantilla_admin AND activo) > 1` |
| Rol con usuarios activos | Validación en aplicación al desactivar rol: `COUNT(usuarios WHERE rol_id = X AND activo) == 0` |

### 7.3 Consulta de permisos efectivos

```sql
-- Permisos efectivos de un usuario
SELECT p.codigo
FROM usuarios u
JOIN roles_permisos rp ON rp.rol_id = u.rol_id
JOIN permisos p ON p.id = rp.permiso_id
WHERE u.id = :usuario_id
  AND u.activo = true
  AND p.activo = true;
```

**Validación en cada endpoint:**
```
if not usuario.tiene_permiso("pago_coop.registrar"):
    return 403 Forbidden
```

---

## 8. Matriz de permisos por CU (referencia cruzada)

Esta tabla mapea cada CU protegido a los permisos que requiere. Es la vista que QA usa para construir los casos de prueba de autorización.

| CU | Permisos requeridos |
|---|---|
| CU-CR-001 | `comunidad.ver`, `comunidad.editar`, `catalogo.ver`, `catalogo.editar` |
| CU-CR-003 | `habitante.ver`, `habitante.crear`, `habitante.editar`, `habitante.baja` |
| CU-CR-004 | `cooperacion.ver`, `cooperacion.editar` |
| CU-CR-005 | `obligacion.ver`, `obligacion.generar`, `obligacion.ajustar`, `obligacion.cancelar` |
| CU-CR-006 | `pago_coop.ver`, `pago_coop.registrar` |
| CU-CR-007 | `recargo.ver`, `recargo.calcular`, `recargo.ajustar`, `recargo.condonar` |
| CU-CR-008 | `multa.ver`, `multa.crear`, `multa.editar`, `multa.cancelar` |
| CU-CR-009 | `pago_multa.ver`, `pago_multa.registrar` |
| CU-CR-010 | `catalogo.ver`, `catalogo.editar` |
| CU-CR-011 | `persona_externa.ver`, `persona_externa.crear`, `persona_externa.editar` |
| CU-CR-012 | `gasto.ver`, `gasto.crear`, `gasto.editar`, `gasto.cancelar` |
| CU-CR-013 | `pago_gasto.ver`, `pago_gasto.registrar`, `correccion.registrar`, `reembolso.registrar` |
| CU-CR-014 | `reunion.ver`, `reunion.gestionar` |
| CU-CR-017 | `documento.ver`, `documento.emitir` |
| CU-CR-018 | `plantilla.ver`, `plantilla.editar` |
| CU-CR-019 | `comite.ver`, `comite.editar`, `cargo.ver`, `cargo.asignar` |
| CU-CR-020 | `corte.ver`, `corte.generar`, `corte.revisar`, `corte.cerrar`, `corte.reabrir`, `corte.aceptar` |
| CU-CR-021 | `reporte.ver`, `reporte.exportar` |
| CU-CR-022 | (público + validación de rol activo; no usa permisos RBAC) |
| CU-CR-023 | `usuario.ver`, `usuario.gestionar`, `rol.ver`, `rol.gestionar`, `permiso.ver` |
| CU-CR-025 | `bitacora.ver`, `bitacora.exportar` |

---

## 9. Eventos de auditoría

Todos los eventos del modelo RBAC se registran en la bitácora (CU-CR-025).

| Evento | Datos registrados |
|---|---|
| Creación de rol | Usuario autorizante, nombre de rol, permisos asignados, timestamp |
| Edición de rol | Usuario autorizante, nombre de rol, permisos previos y nuevos, timestamp |
| Desactivación de rol | Usuario autorizante, nombre de rol, timestamp |
| Creación de usuario | Usuario autorizante, email, rol asignado, timestamp |
| Edición de usuario | Usuario autorizante, email, cambios realizados, timestamp |
| Cambio de rol de usuario | Usuario autorizante, email afectado, rol anterior y nuevo, timestamp |
| Desactivación de usuario | Usuario autorizante, email, timestamp, sesiones cerradas |
| Intento denegado por falta de permiso | Usuario que intenta, permiso requerido, recurso, IP, timestamp |
| Intento denegado por salvaguarda | Usuario autorizante, acción intentada, motivo (último admin / rol con usuarios) |
| Asignación de permiso inválido | Usuario autorizante, permiso intentado, timestamp |
| Cierre de sesiones por desactivación | Usuario afectado, timestamp, sesiones cerradas |

---

## 10. Casos de prueba de autorización (guía para QA)

Para cada CU protegido, QA debe construir al menos dos casos:

1. **Acceso permitido:** usuario con el permiso requerido ejecuta la acción → éxito.
2. **Acceso denegado:** usuario sin el permiso requerido intenta la acción → 403 + auditoría.

**Matriz mínima de pruebas por rol plantilla:**

| Rol | Acción permitida (ejemplo) | Acción denegada (ejemplo) |
|---|---|---|
| Administrador | `rol.gestionar` | `pago_coop.registrar` |
| Tesorero | `pago_coop.registrar` | `usuario.gestionar` |
| Secretario | `habitante.crear` | `pago_coop.registrar` |

**Casos adicionales obligatorios:**

- Usuario sin rol activo → login denegado (CU-CR-022).
- Usuario desactivado → login denegado.
- Cambio de rol con sesión activa → permisos actualizados en siguiente petición.
- Intento de desactivar último admin → denegado.
- Intento de desactivar rol con usuarios → denegado.
- Intento de asignar segundo rol → denegado.
- Intento de crear rol vacío → denegado.
- Intento de crear rol con nombre duplicado → denegado.
- Intento de crear usuario con email duplicado → denegado.

---

## 11. Glosario

| Término | Definición |
|---|---|
| **Permiso** | Unidad atómica de autorización (`modulo.accion`). |
| **Rol** | Conjunto configurable de permisos con nombre único. |
| **Usuario** | Cuenta con login. Tiene exactamente un rol. |
| **Permisos efectivos** | Permisos del rol asignado al usuario. |
| **Rol plantilla** | Rol predefinido por el sistema (Administrador, Tesorero, Secretario). Modificable por el administrador. |
| **Rol combinado** | Rol creado por el administrador con la unión de permisos de varios roles, para usuarios que necesitan permisos mixtos. |
| **Cargo** | Posición comunitaria (presidente, tesorero, etc.). No otorga acceso automático. |
| **Salvaguarda** | Regla de integridad que protege al sistema de configuraciones inválidas (ej. último admin). |
| **Autobloqueo** | Situación en la que un usuario se quita a sí mismo los permisos necesarios para revertir el cambio. Prevenido por RBAC-RN-13. |

---

## 12. Referencias

- [CU-CR-022 — Autenticación y sesiones](./CU-CR-022.md)
- [CU-CR-023 — Gestión de permisos, roles y usuarios](./CU-CR-023.md)
- [CU-CR-025 — Bitácora de auditoría](./CU-CR-025.md)
- [Decisiones](../decisiones/README.md)
- [Tabla maestra](../06-catalogo-casos-de-uso/01-tabla-maestra.md)

---

## 13. Changelog

| Versión | Fecha | Cambio |
|---|---|---|
| 1.0 | 21/11/2026 | Versión inicial. Modelo de 3 capas, 56 permisos atómicos, 3 roles plantilla, 14 reglas RBAC, 5 casuísticas especiales. |

---

**Fin del documento.**