# Guía de frontend: multiempresa y permisos

Documento para el desarrollador de frontend. Describe cómo funciona cada endpoint nuevo o cambiado, qué debe guardar la sesión y cómo deben comportarse las pantallas.

El backend ya expone todo lo necesario para login multiempresa, empresas, usuarios, permisos por rol, permisos por usuario y permisos distintos por empresa. El punto 3 (bloquear la API con los códigos del catálogo) queda para más adelante. Mientras tanto el menú y los botones se controlan en frontend con `permisos` y `rutas`. La API de negocio sigue pidiendo solo sesión autenticada con empresa.

Base local: `http://localhost:8000`  
Prefijo: `/api/v1`  
JSON: camelCase (`empresaId`, `requiereSeleccionEmpresa`, `accesoTotal`).

---

## 1. Estado actual

Listo en backend:

- Login con correo o cédula y selección de empresa.
- JWT con `empresa_id`. Toda petición autenticada sin esa claim responde 401.
- Cambio de empresa con token nuevo.
- CRUD de empresas, datos de la empresa de sesión, opciones y conexiones por empresa.
- Usuarios asignados a una o varias empresas.
- Catálogo de módulos, opciones y acciones.
- Plantilla de permisos por rol, por empresa.
- Extras de permisos por usuario, por empresa.
- Login, cambio de empresa y `GET /Permisos/mios` devuelven el menú de la empresa de sesión.
- Tareas Wisphub y respaldo Teccial usan la empresa de la sesión.

Pendiente a propósito:

- Punto 3: `[RequierePermiso]` en los controladores de negocio.

Fuera de este alcance:

- Mikrotik (`NetworkDevice`) sigue usando `Empresa = "Unittel"`.

Antes de probar menús con usuarios que no son SuperAdmin, hay que asignar la plantilla del rol en cada empresa. SuperAdmin tiene `accesoTotal: true` y ve todo.

---

## 2. Contrato común

Todas las respuestas usan:

```json
{
  "success": true,
  "data": {},
  "errorCode": null,
  "message": null,
  "errors": []
}
```

Si `success` es `false`, leer `errorCode` y `message`.

Códigos HTTP habituales:

| HTTP | Cuándo |
|---|---|
| 200 | Operación correcta |
| 400 | Validación (`Auth.EmpresaNoPertenece`, `Permisos.Validation`, etc.) |
| 401 | Sin token, token vencido o sesión sin empresa |
| 403 | Rol insuficiente en endpoints que sí validan rol |
| 404 | Recurso no encontrado. Login con clave incorrecta también responde 404 `Auth.InvalidCredentials` |
| 409 | Duplicado (RUC, email, código de módulo) |

Header de sesión:

```http
Authorization: Bearer {token}
```

No enviar `empresaId` en clientes, contratos, facturas, tickets, bodega ni Wisphub. El backend toma la empresa del JWT.

---

## 3. Sesión en frontend

Guardar después de un login o cambio de empresa con token:

| Campo | Uso |
|---|---|
| `token` | Header Authorization |
| `expiracion` | Cierre de sesión |
| `empresaId` | Empresa activa |
| `empresa` | Nombre comercial, razón social, RUC |
| `roles` | SuperAdmin, Administrador, Tecnico, etc. |
| `accesoTotal` | Si es `true`, no filtrar menú |
| `permisos` | Códigos `modulo.opcion.accion`, por ejemplo `clientes.lista.ver` |
| `rutas` | Rutas visibles, por ejemplo `/table/lista-clientes` |
| `zonaHoraria` | Reloj de la empresa |

Reglas de menú:

1. Si `accesoTotal` es `true`, mostrar todo.
2. Si no, mostrar una opción solo si su `ruta` está en `rutas`.
3. Mostrar botón Agregar / Editar / Eliminar solo si existe el código correspondiente en `permisos`.
4. `ver` es el permiso mínimo para entrar a la pantalla.

Al cambiar de empresa:

1. Llamar `POST /Auth/cambiar-empresa`.
2. Reemplazar token y todos los campos de sesión.
3. Recargar menú, listas y pantallas abiertas.
4. No reutilizar datos de la empresa anterior.

Si una petición autenticada responde 401 con `Auth.EmpresaSesionRequerida`, cerrar sesión y volver al login.

---

## 4. Auth

### `POST /api/v1/Auth/login`

Anónimo. El campo `usuario` acepta correo o cédula.

```json
{
  "usuario": "admin@fusion.com",
  "password": "********",
  "rememberMe": true,
  "empresaId": null
}
```

`empresaId` es opcional.

**Caso A. Una sola empresa, o ya enviaron `empresaId`.**  
`success: true`, hay `token`. Guardar sesión y entrar.

**Caso B. Varias empresas y no enviaron `empresaId`.**  
`success: true`, **sin token**. No crear sesión todavía.

```json
{
  "success": true,
  "data": {
    "requiereSeleccionEmpresa": true,
    "token": "",
    "empresasDisponibles": [
      {
        "id": 3,
        "publicId": "...",
        "razonSocial": "Unittel S.A.",
        "nombreComercial": "Unittel S.A.",
        "ruc": "...",
        "esPrincipal": true
      }
    ]
  }
}
```

Pantalla: listar `empresasDisponibles`, marcar la principal, y volver a llamar el mismo login con el `empresaId` elegido.

**Caso C. Usuario sin empresa.** 401 `Auth.UsuarioSinEmpresa`.  
**Caso D. Empresa ajena o inactiva.** 400 `Auth.EmpresaNoPertenece` o `Auth.EmpresaInactiva`.

Respuesta con sesión:

```json
{
  "token": "...",
  "expiracion": "2026-12-28T00:00:00Z",
  "userName": "admin",
  "nombres": "Administrador",
  "email": "admin@fusion.com",
  "roles": ["SuperAdmin"],
  "accesoTotal": true,
  "permisos": ["dashboard.principal.ver"],
  "rutas": ["/dashboard"],
  "empresaId": 3,
  "empresa": {
    "id": 3,
    "nombreComercial": "Unittel S.A.",
    "razonSocial": "Unittel S.A.",
    "ruc": "...",
    "esPrincipal": true
  },
  "zonaHoraria": "America/Guayaquil",
  "requiereSeleccionEmpresa": false,
  "empresasDisponibles": []
}
```

Frontend actual: no guardar `authToken` solo porque `success` sea `true`. Primero mirar `requiereSeleccionEmpresa` y `token`.

### `GET /api/v1/Auth/empresas`

Autenticado. Lista las empresas activas del usuario para el selector de la barra superior.

### `POST /api/v1/Auth/cambiar-empresa`

Autenticado.

```json
{ "empresaId": 2 }
```

Devuelve el mismo cuerpo que un login con sesión: token nuevo, empresa nueva, permisos y rutas de esa empresa. Reemplazar la sesión completa.

---

## 5. Empresas

Roles: SuperAdmin administra todas. Administrador solo ve y edita la de su sesión, salvo `GET /Empresa/actual`.

### `GET /api/v1/Empresa/actual`

Cualquier usuario autenticado. Datos de la empresa de sesión. Pantalla **Datos de la empresa**.

### `PUT /api/v1/Empresa/actual`

SuperAdmin y Administrador. Mismo cuerpo que `EmpresaUpdateDto`.

### `GET /api/v1/Empresa/activas`

SuperAdmin y Administrador. Combo para asignar empresas a usuarios. SuperAdmin ve todas las activas. Administrador ve solo las suyas.

### `GET /api/v1/Empresa`

Solo SuperAdmin. Lista paginada.

Query: `filtro`, `busqueda`, `registrosPorPagina`, `numeroPagina`.

### `GET /api/v1/Empresa/{id}`

SuperAdmin cualquiera. Administrador solo la de su sesión.

### `POST /api/v1/Empresa`

Solo SuperAdmin. Preferir esta ruta. `POST /api/v1/Empresa/crear` se mantiene por compatibilidad.

```json
{
  "ruc": "1790000004001",
  "razonSocial": "Nueva Empresa S.A.",
  "nombreComercial": "Nueva Empresa",
  "descripcion": "",
  "telefono": "",
  "email": "",
  "sitioWeb": "",
  "direccion": "",
  "logoUrl": "",
  "logoFacturaUrl": "",
  "longitud": 0,
  "latitud": 0,
  "zonaHoraria": "America/Guayaquil"
}
```

Al crear, el backend siembra opciones iniciales y asigna la empresa al SuperAdmin que la creó. Después hay que:

1. Asignar esa empresa a los usuarios que deban entrar.
2. Configurar conexiones Wisphub / Contifico de esa empresa.
3. Cambiar a esa empresa y asignar plantillas de roles.

### `PUT /api/v1/Empresa/{id}`

SuperAdmin cualquiera. Administrador solo la de su sesión.

### `PATCH /api/v1/Empresa/{id}/estado`

Solo SuperAdmin.

```json
{ "isActive": false }
```

No se puede desactivar la empresa de la sesión actual.

Pantallas:

- SuperAdmin: lista, crear, editar, activar/desactivar.
- Administrador: solo datos de la empresa actual.
- Selector superior: `GET /Auth/empresas` + `POST /Auth/cambiar-empresa`.

---

## 6. Usuarios y empresas del usuario

Todos estos endpoints piden rol SuperAdmin o Administrador.

La lista de usuarios siempre filtra por la empresa de la sesión, también para SuperAdmin. Para ver usuarios de Teccial, SuperAdmin debe cambiar a Teccial.

### `GET /api/v1/Usuarios`

Query: `filtro`, `estadosIds`, `documentoIdentidad`, `nombres`, `rolDescripcion`, `registrosPorPagina`, `numeroPagina`.  
No hace falta enviar `empresaId`: el backend lo pisa con la sesión.

### `GET /api/v1/Usuarios/{id}`

### `GET /api/v1/Usuarios/roles`

Lista roles activos: `id`, `name`, `descripcion`. El `id` se usa en permisos de rol.

### `POST /api/v1/Usuarios`

```json
{
  "userName": "jperez",
  "nombres": "Juan Perez",
  "email": "jperez@empresa.com",
  "phoneNumber": "0990000000",
  "documentoIdentidad": "0102030405",
  "roles": ["Tecnico"],
  "isActive": true,
  "password": null,
  "empresaIds": [2, 3],
  "empresaPrincipalId": 3
}
```

Si `password` viene vacío, el backend genera una temporal y la devuelve una sola vez en `data.passwordTemporal`.  
Si `empresaIds` viene vacío, asigna la empresa de la sesión.  
Solo SuperAdmin puede asignar el rol SuperAdmin.

### `PUT /api/v1/Usuarios/{id}`

Actualiza datos y roles. Las empresas se cambian en el endpoint de empresas.

### `PATCH /api/v1/Usuarios/{id}/estado`

```json
{ "isActive": false }
```

### `PUT /api/v1/Usuarios/{id}/roles`

```json
{ "roles": ["Tecnico"] }
```

Los roles de Identity son globales. El menú no sale del rol solo: sale de la plantilla de ese rol **en la empresa de sesión**, más los extras del usuario en esa empresa.

### `POST /api/v1/Usuarios/{id}/reset-password`

### `GET /api/v1/Usuarios/{id}/empresas`

```json
{
  "usuarioId": "...",
  "empresaIds": [2, 3],
  "empresaPrincipalId": 3
}
```

### `PUT /api/v1/Usuarios/{id}/empresas`

```json
{
  "empresaIds": [2, 3],
  "empresaPrincipalId": 3
}
```

Debe quedar al menos una empresa activa. Administrador solo puede asignar empresas a las que él pertenece.

Pantalla de usuario: datos, roles, empresas (multi-select + principal) y un acceso a permisos.

---

## 7. Permisos

Hay tres capas:

1. **Catálogo**: módulos, opciones, acciones. Códigos como `clientes.lista.ver`.
2. **Plantilla del rol**: lo que recibe todo usuario con ese rol en esa empresa.
3. **Extras del usuario**: se suman a la plantilla, solo en esa empresa.

Permiso efectivo = SuperAdmin todo; resto = unión de rol + extras, filtrado por empresa de sesión.

Acciones posibles: `ver`, `agregar`, `editar`, `eliminar`. Si se asigna `editar` sin `ver`, el backend agrega `ver` solo.

### `GET /api/v1/Permisos/mios`

Cualquier usuario autenticado. Útil para refrescar menú sin volver a loguear.

```json
{
  "accesoTotal": false,
  "empresaId": 3,
  "permisos": ["dashboard.principal.ver"],
  "rutas": ["/dashboard"],
  "modulos": []
}
```

`modulos` ya viene filtrado: solo opciones y acciones permitidas.

### `GET /api/v1/Permisos/catalogo?incluirInactivos=false`

SuperAdmin y Administrador. Árbol completo para las pantallas de asignación.

Cada acción trae `id` y `permiso` (`clientes.lista.editar`). En los PUT se envían **ids de acción**, no códigos.

### Permisos de rol

`GET /api/v1/Permisos/roles/{rolId}`  
SuperAdmin y Administrador. Devuelve la plantilla **de la empresa de sesión**.

```json
{
  "rolId": "...",
  "empresaId": 3,
  "nombre": "Tecnico",
  "accesoTotal": false,
  "editable": true,
  "accionIdsAsignados": [1],
  "permisosAsignados": ["dashboard.principal.ver"],
  "catalogo": { "modulos": [] }
}
```

`PUT /api/v1/Permisos/roles/{rolId}`  
Solo SuperAdmin.

```json
{ "accionIds": [1, 2] }
```

Reemplaza la plantilla de ese rol en la empresa de sesión. No toca las otras empresas.  
El rol SuperAdmin no se edita: responde 400 `Permisos.Rol.SuperAdmin`.  
Administrador puede consultar, no guardar: 400 `Permisos.Rol.SinEdicion`.

Pantalla: elegir rol, marcar acciones, guardar. Si SuperAdmin cambia de empresa, recargar la plantilla: Tecnico en Unittel puede ser distinto a Tecnico en Teccial.

### Permisos de usuario

`GET /api/v1/Permisos/usuarios/{usuarioId}`  
`PUT /api/v1/Permisos/usuarios/{usuarioId}`  

SuperAdmin y Administrador. Trabajan sobre la empresa de sesión.

```json
{
  "usuarioId": "...",
  "empresaId": 3,
  "roles": ["Tecnico"],
  "accesoTotal": false,
  "editable": true,
  "accionIdsRol": [1],
  "accionIdsUsuario": [2],
  "accionIdsEfectivos": [1, 2],
  "accionIdsAsignados": [2],
  "permisosAsignados": ["dashboard.principal.ver", "clientes.lista.ver"],
  "catalogo": { "modulos": [] }
}
```

En la pantalla:

- Acciones de `accionIdsRol`: marcadas y bloqueadas. Vienen del rol.
- Acciones de `accionIdsUsuario`: extras editables.
- El PUT envía **solo extras**, no la plantilla del rol.

```json
{ "accionIds": [2] }
```

Si se envían también los ids del rol, quedarían guardados como extras. No hace falta: el efectivo ya une ambos.

SuperAdmin no se asigna: 400 `Permisos.Usuario.SuperAdmin`.

### Catálogo administrable

SuperAdmin y Administrador.

| Método | Ruta | Uso |
|---|---|---|
| GET | `/Permisos/modulos` | Lista módulos |
| POST | `/Permisos/modulos` | Crea módulo |
| PUT | `/Permisos/modulos/{id}` | Edita nombre, orden, estado |
| PATCH | `/Permisos/modulos/{id}/estado` | Activa o desactiva |
| DELETE | `/Permisos/modulos/{id}` | Desactiva |
| GET | `/Permisos/opciones/{id}` | Detalle de opción |
| POST | `/Permisos/opciones` | Crea opción y la acción `ver` |
| PUT | `/Permisos/opciones/{id}` | Edita nombre, ruta, orden, módulo |
| PATCH | `/Permisos/opciones/{id}/estado` | Activa o desactiva |
| DELETE | `/Permisos/opciones/{id}` | Desactiva |
| POST | `/Permisos/opciones/{id}/acciones` | Crea `agregar`, `editar` o `eliminar` |
| PUT | `/Permisos/acciones/{id}` | Edita acción |
| PATCH | `/Permisos/acciones/{id}/estado` | Activa o desactiva |
| DELETE | `/Permisos/acciones/{id}` | Desactiva |

Crear módulo:

```json
{ "codigo": "reportes", "nombre": "Reportes", "orden": 140, "isActive": true }
```

Código de módulo: minúsculas, inicia con letra, letras/números/`_`.

Crear opción:

```json
{
  "moduloCodigo": "reportes",
  "codigo": "reportes.mensual",
  "nombre": "Reporte mensual",
  "ruta": "/reportes/mensual",
  "orden": 10,
  "isActive": true
}
```

El código debe empezar por `{moduloCodigo}.`. La ruta debe empezar por `/`. El backend crea sola la acción `ver`.

Crear acción extra:

```json
{ "codigo": "editar", "nombre": "Editar", "orden": 30, "isActive": true }
```

La acción `ver` no se desactiva. Para ocultar la pantalla se desactiva la opción.

Después de crear un módulo nuevo:

1. Crear opción y acciones.
2. Entrar a cada empresa donde deba verse.
3. Asignarlo a roles o usuarios de esa empresa.
4. Crear la pantalla en frontend con esa `ruta`.

Hasta el punto 3, la API nueva del módulo seguirá pidiendo solo sesión, igual que el resto.

---

## 8. Opciones de la empresa

Trabajan siempre sobre la empresa de sesión.

### `GET /api/v1/opciones/empresa`

SuperAdmin y Administrador. Lista `clave`, `valor`, `descripcion`.

### `GET /api/v1/opciones?clave=Finanzas.Recaudacion.CajeroUsuarioId`

Cualquier autenticado. Una opción de la empresa actual.

### `PUT /api/v1/opciones`

```json
{
  "clave": "Finanzas.Recaudacion.CajeroUsuarioId",
  "valor": "9d003a06-c203-47c8-9606-7a5a83257b1e",
  "descripcion": "Cajero por defecto"
}
```

Pantalla **Opciones de la empresa**: tabla editable de la sesión. Al cambiar de empresa, recargar.

---

## 9. Conexiones Wisphub y Contifico

`/api/v1/conexiones`  
Solo SuperAdmin y Administrador. Siempre de la empresa de sesión.

### `GET /api/v1/conexiones?proveedor=Wisphub`

`proveedor` es opcional: `Wisphub` o `Contifico`.

Si `esSecreto` es `true`, `valor` viene `null` y `vista` trae el valor enmascarado. No pedir al usuario el secreto actual para mostrarlo.

Claves Wisphub: `ApiKey`, `BaseUrl`, `Cuenta`, `CuentaMapeo`, `DominioUsuario`.  
Claves Contifico: `SecretKey`, `PosToken`, `BaseUrl`.

### `PUT /api/v1/conexiones`

```json
{
  "proveedor": "Wisphub",
  "clave": "ApiKey",
  "valor": "nuevo-valor",
  "esSecreto": true
}
```

### `POST /api/v1/conexiones/wisphub/cargar`

Crea las claves Wisphub faltantes de la empresa actual. Devuelve `creadas` y `conservadas`.

### `POST /api/v1/conexiones/contifico/cargar`

Igual para Contifico.

Pantalla: al entrar a Conexiones, listar. Si faltan claves, ofrecer Cargar. Al cambiar de empresa, recargar: Unittel y Teccial tienen cuentas distintas.

---

## 10. Tareas Wisphub de la sesión

`/api/v1/Tareas/...`  
Autenticado. Usan la cuenta Wisphub de la empresa de sesión. No enviar empresa en el body.

| Método | Ruta | Body |
|---|---|---|
| POST | `/Tareas/descargar-planes-wisphub` | vacío |
| POST | `/Tareas/descargar-facturas-wisphub` | filtro Wisphub |
| POST | `/Tareas/descargar-tickets-wisphub` | filtro Wisphub |
| POST | `/Tareas/enriquecer-tickets-wisphub` | vacío |
| POST | `/Tareas/descargar-clientes-wisphub` | filtro Wisphub |
| POST | `/Tareas/enriquecer-clientes-wisphub` | vacío |
| POST | `/Tareas/descargar-servicios-adicionales-wisphub` | filtro opcional |
| POST | `/Tareas/sincronizar-planes-wisphub` | vacío |
| POST | `/Tareas/sincronizar-servicios-wisphub` | request opcional |
| POST | `/Tareas/sincronizar-facturas-wisphub` | request de sincronización |

Responden el `guid` de la tarea. El proceso sigue en segundo plano.

Filtro de facturas (nombres JSON de Wisphub):

```json
{
  "estado": "",
  "fecha_emision__range_0": "2026-12-01",
  "fecha_emision__range_1": "2026-12-27"
}
```

Si la empresa no tiene Wisphub configurado, la API responde error de configuración. La pantalla debe pedir completar Conexiones.

---

## 11. Respaldo Wisphub Teccial

`/api/v1/wisphub-teccial`  
Autenticado. Solo funciona si la sesión es la empresa Teccial. En Unittel debe ocultarse o mostrar el mensaje del backend.

Las descargas responden el id de tarea. Los GET listan el respaldo ya bajado.

| Método | Ruta | Notas |
|---|---|---|
| POST | `/wisphub-teccial/servicios/descargar` | `{ "estado": "Activo" }` un estado por llamada |
| POST | `/wisphub-teccial/servicios/enriquecer` | mismo `estado` |
| GET | `/wisphub-teccial/servicios` | listado |
| GET | `/wisphub-teccial/servicios/{id}` | detalle |
| POST | `/wisphub-teccial/servicios-adicionales/descargar` | vacío |
| GET | `/wisphub-teccial/servicios-adicionales` | listado |
| GET | `/wisphub-teccial/servicios-adicionales/{id}` | detalle |
| POST | `/wisphub-teccial/facturas/descargar` | rango de fechas obligatorio |
| GET | `/wisphub-teccial/facturas` | listado |
| GET | `/wisphub-teccial/facturas/{id}` | detalle |
| POST | `/wisphub-teccial/tickets/descargar` | rango de creación obligatorio |
| POST | `/wisphub-teccial/tickets/enriquecer` | vacío |
| GET | `/wisphub-teccial/tickets` | listado |
| GET | `/wisphub-teccial/tickets/{id}` | detalle |
| POST | `/wisphub-teccial/planes/descargar` | vacío |
| POST | `/wisphub-teccial/planes/enriquecer` | vacío |
| GET | `/wisphub-teccial/planes` | listado |
| GET | `/wisphub-teccial/planes/{id}` | detalle |

---

## 12. Pantallas que debe armar el frontend

1. **Login.** Correo o cédula, contraseña, recordar sesión.
2. **Elegir empresa.** Solo si `requiereSeleccionEmpresa`.
3. **Selector de empresa** en la barra. Visible si `GET /Auth/empresas` trae más de una.
4. **Lista de empresas.** Solo SuperAdmin.
5. **Crear / editar empresa.** SuperAdmin. Administrador solo datos de la actual.
6. **Datos de la empresa.** `GET/PUT /Empresa/actual`.
7. **Opciones de la empresa.**
8. **Lista de usuarios** de la empresa de sesión, con empresas y roles.
9. **Permisos del rol.** SuperAdmin edita; Administrador consulta. Recargar al cambiar de empresa.
10. **Permisos del usuario.** Rol bloqueado + extras editables, de la empresa de sesión.
11. **Catálogo de módulos y opciones.**
12. **Conexiones** Wisphub y Contifico de la sesión.
13. **Tareas Wisphub** de la sesión.
14. **Respaldo Teccial.** Solo con sesión Teccial.

El menú de esas pantallas nuevas ya está en el catálogo:

| Opción | Ruta | Permiso mínimo |
|---|---|---|
| Datos de la empresa | `/sistema/empresa` | `sistema.empresa.ver` |
| Opciones de la empresa | `/sistema/opciones-empresa` | `sistema.opciones_empresa.ver` |
| Conexiones | `/sistema/conexiones` | `sistema.conexiones.ver` |
| Tareas Wisphub | `/sistema/wisphub-tareas` | `sistema.wisphub_tareas.ver` |
| Respaldo Wisphub Teccial | `/sistema/wisphub-teccial` | `sistema.wisphub_teccial.ver` |
| Lista de permisos | `/table-gestion-permisos/lista-permisos` | `gestion_permisos.roles.ver` |
| Lista de usuarios | `/gestion-usuarios/lista-usuarios` | `gestion_permisos.usuarios.ver` |
| Lista de empresas | `/plataforma/empresas` | `plataforma.empresas.ver` |

---

## 13. Qué no debe hacer el frontend

- No hardcodear `empresaId = 3`.
- No mandar `empresaId` en las APIs de negocio.
- No crear sesión cuando el login pide elegir empresa.
- No reutilizar el token viejo después de `cambiar-empresa`.
- No mezclar en el PUT de usuario los ids del rol con los extras.
- No asumir que el mismo rol ve lo mismo en Unittel y Teccial.
- No mostrar secretos de conexiones: usar `vista`.
- No filtrar el menú por nombre de rol. Filtrar por `rutas` y `permisos`.

---

## 14. Orden sugerido de implementación

1. Login y selección de empresa.
2. Guardar sesión nueva y interceptor con Bearer.
3. Menú por `rutas` / `accesoTotal`.
4. Selector y cambio de empresa, con recarga total.
5. Empresas, datos, opciones y conexiones.
6. Usuarios y asignación de empresas.
7. Permisos de rol y de usuario, por empresa de sesión.
8. Tareas Wisphub y respaldo Teccial.
9. Botones por `agregar` / `editar` / `eliminar`.

Cuando eso esté, el sistema puede operar multiempresa. El candado de API del punto 3 se agrega después, sin cambiar este contrato de login, sesión y menú.
