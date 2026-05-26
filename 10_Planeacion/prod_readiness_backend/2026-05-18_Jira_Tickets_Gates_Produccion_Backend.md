# Jira Tickets - Gates de Produccion Backend

Fecha: `2026-05-18`

Objetivo:
- convertir los hallazgos confirmados de readiness de produccion backend en tickets de Jira no ambiguos;
- dejar todas las decisiones funcionales y tecnicas ya tomadas;
- definir criterios de aceptacion verificables.

Documento fuente de hallazgos:
- [2026-05-18_Auditoria_Gates_Produccion_Backend.md](C:/Users/djlop/OneDrive/DIEGO/UVG/2026/primer%20semestre/Proyectos/Quiniela-Documentacion/10_Planeacion/prod_readiness_backend/2026-05-18_Auditoria_Gates_Produccion_Backend.md)

## Reglas de este backlog

- Ningun ticket deja decisiones abiertas.
- Ningun ticket usa formulaciones vagas como `mejorar`, `revisar` o `hardening general`.
- Cada ticket define alcance, no-alcance y criterios observables.
- Los tickets estan redactados para implementacion directa en backend.

## Orden Recomendado

1. `BE02-T01`
2. `BE02-T02`
3. `BE04-T01`
4. `BE06-T01`
5. `BE01-T01`
6. `BE01-T02`
7. `BE01-T03`
8. `BE03-T01`
9. `BE03-T02`
10. `BE07-T01`
11. `BE07-T02`
12. `BE09-T01`
13. `BE08-T01`
14. `BE08-T02`
15. `BE07-T03`

## Tickets

### BE02-T01 - Activar RLS en todas las tablas de negocio del esquema public expuestas por Supabase API

Objetivo:
- activar `ROW LEVEL SECURITY` en cada tabla de negocio del esquema `public` que hoy queda expuesta por la API de Supabase.

Incluye:
- migracion SQL versionada;
- tablas de negocio del esquema `public` creadas por las migraciones actuales.

Decisiones tomadas:
- se habilita RLS en todas las tablas de negocio expuestas por `public`;
- no se dejan excepciones temporales;
- este ticket no modifica el esquema expuesto en `supabase/config.toml`.

No incluye:
- definicion de policies detalladas por tabla;
- cambios de frontend;
- cambios de infraestructura externa.

Criterios de aceptacion:
- existe una nueva migracion SQL versionada;
- la migracion contiene `ALTER TABLE ... ENABLE ROW LEVEL SECURITY` para cada tabla de negocio expuesta en `public`;
- no queda ninguna tabla de negocio de `public` sin `RLS` habilitado;
- el cambio queda totalmente trazado en el repo.

Prioridad: `Blocker`

Gate: `BE-02`

### BE02-T02 - Definir policies RLS deny-by-default y owner-scoped para User, Pick y PaymentProof

Objetivo:
- cerrar a nivel base el acceso de `User`, `Pick` y `PaymentProof` con policies explicitas que niegan por defecto y acotan el acceso a owner cuando corresponda.

Incluye:
- policies RLS para `SELECT`, `INSERT`, `UPDATE` y `DELETE` segun aplique;
- ownership por usuario autenticado sobre registros propios.

Decisiones tomadas:
- `anon` no puede leer ni escribir;
- usuario autenticado solo accede a sus propios registros;
- revision administrativa de `PaymentProof` no se expone a clientes directos via policy abierta;
- el backend con credenciales privilegiadas mantiene las operaciones administrativas.

No incluye:
- policies para todas las demas tablas del sistema;
- rediseño del modelo de permisos del frontend.

Criterios de aceptacion:
- existe migracion SQL con `CREATE POLICY` explicitas para `User`, `Pick` y `PaymentProof`;
- no existe policy amplia tipo `authenticated can read all`;
- el ownership esta definido con el identificador de autenticacion correcto;
- queda documentada en el ticket una matriz final de acceso por tabla y operacion.

Prioridad: `Blocker`

Gate: `BE-02`

### BE04-T01 - Rechazar PUT /picks/matches/:matchId cuando match.status sea distinto de PROGRAMADO

Objetivo:
- hacer que `PUT /picks/matches/:matchId` rechace cualquier guardado o edicion de pick si el partido no esta en `PROGRAMADO`.

Incluye:
- logica de dominio;
- coordinacion de persistencia;
- tests unitarios e integracion.

Decisiones tomadas:
- una operacion de pick solo es valida si `match.status === PROGRAMADO` y la ventana temporal sigue abierta;
- `EN_JUEGO`, `FINALIZADO`, `POSTERGADO`, `SUSPENDIDO` y `CANCELADO` bloquean siempre;
- el rechazo responde `409` con `code: "lock_closed"`.

No incluye:
- cambios a UI;
- cambios a calendario publico.

Criterios de aceptacion:
- la logica de bloqueo usa `match.status` explicitamente;
- la capa de persistencia tambien impide la escritura cuando `status !== PROGRAMADO`;
- existen tests para `EN_JUEGO`, `FINALIZADO`, `POSTERGADO`, `SUSPENDIDO` y `CANCELADO`;
- la API responde `409` con `code: "lock_closed"` en todos esos casos.

Prioridad: `Blocker`

Gate: `BE-04`

### BE06-T01 - Reintentar 3 veces con backoff el fetch de resultados externos ante 429, timeout y 5xx

Objetivo:
- volver resiliente el fetch de resultados oficiales con una politica fija de reintentos para fallos transitorios del provider.

Incluye:
- reintentos dentro del provider HTTP;
- tests del comportamiento de retry.

Decisiones tomadas:
- se reintenta solo ante `429`, timeout de red y respuestas `5xx`;
- no se reintenta ante `401`, `403`, `404` ni payload invalido;
- total de intentos: `3`;
- backoff fijo por intento: `500 ms`, `1500 ms`, `3500 ms`;
- agotados los intentos, se retorna `external_dependency_error`.

No incluye:
- scheduler;
- fallback a otro provider;
- cambios de producto sobre fuente de resultados.

Criterios de aceptacion:
- el provider realiza hasta 3 intentos en fallos transitorios;
- errores no reintentables fallan inmediatamente;
- existen tests que validan numero de intentos y error final;
- el contrato externo mantiene `502` con `code: "external_dependency_error"` al agotar intentos.

Prioridad: `Blocker`

Gate: `BE-06`

### BE01-T01 - Denegar a ADMIN cambios de functional-status sobre cuentas ADMIN y SUPER_ADMIN

Objetivo:
- separar de forma verificable los permisos de `ADMIN` y `SUPER_ADMIN` en `PATCH /users/:userId/functional-status`.

Incluye:
- autorizacion del endpoint `PATCH /users/:userId/functional-status`;
- tests de reglas por rol actor y rol target.

Decisiones tomadas:
- `ADMIN` solo puede cambiar estado de cuentas `USER`;
- `ADMIN` no puede cambiar cuentas `ADMIN`;
- `ADMIN` no puede cambiar cuentas `SUPER_ADMIN`;
- `SUPER_ADMIN` puede cambiar cuentas `USER`, `ADMIN` y `SUPER_ADMIN`;
- rechazo por permiso insuficiente: `403 forbidden`.

No incluye:
- rediseño completo de RBAC;
- nuevos endpoints administrativos.

Criterios de aceptacion:
- existe diferenciacion explicita entre `ADMIN` y `SUPER_ADMIN` en la autorizacion;
- hay tests de integracion para los 4 casos criticos de actor/target;
- la documentacion del modulo queda alineada con la nueva regla.

Prioridad: `High`

Gate: `BE-01`

### BE01-T02 - Limitar POST /matches/:matchId/result/manual a 10 requests por 10 minutos por actor+IP

Objetivo:
- imponer un limite explicito por actor e IP al endpoint de correccion manual de resultados oficiales.

Incluye:
- rate limiting del endpoint admin manual;
- test de ventana y reset.

Decisiones tomadas:
- fingerprint: `actorUserId + IP`;
- ventana: `10 minutos`;
- limite: `10` requests por ventana;
- exceso responde `429` con `code: "too_many_requests"`.

No incluye:
- rate limit global de toda la API;
- cambios de auth.

Criterios de aceptacion:
- el endpoint aplica rate limit por `actorUserId + IP`;
- al exceder el umbral responde `429` con `code: "too_many_requests"`;
- existe test de bloqueo y reset por ventana.

Prioridad: `High`

Gate: `BE-01`

### BE01-T03 - Limitar POST /matches/:matchId/result/sync a 20 requests por 10 minutos por actor+IP

Objetivo:
- imponer un limite explicito por actor e IP al endpoint de sync manual de resultados oficiales.

Incluye:
- rate limiting del endpoint admin sync;
- test de ventana y reset.

Decisiones tomadas:
- fingerprint: `actorUserId + IP`;
- ventana: `10 minutos`;
- limite: `20` requests por ventana;
- exceso responde `429` con `code: "too_many_requests"`.

No incluye:
- scheduler de sync;
- cambios de proveedor.

Criterios de aceptacion:
- el endpoint aplica rate limit por `actorUserId + IP`;
- al exceder el umbral responde `429` con `code: "too_many_requests"`;
- existe test de bloqueo y reset por ventana.

Prioridad: `High`

Gate: `BE-01`

### BE03-T01 - Rechazar claves extra en POST /users con registerUserBodySchema estricto

Objetivo:
- convertir `POST /users` en un contrato cerrado que rechaza claves desconocidas en lugar de ignorarlas.

Incluye:
- cambio de schema;
- actualizacion de tests;
- alineacion de comportamiento esperado.

Decisiones tomadas:
- `registerUserBodySchema` sera `.strict()`;
- payloads con `role`, `status`, `userId`, `createdAt` o cualquier clave extra responden `400 validation_error`;
- ya no se ignoran unknown fields.

No incluye:
- cambios al modelo de usuario;
- cambios a Supabase Auth.

Criterios de aceptacion:
- `registerUserBodySchema` es estricto;
- existe test que verifica rechazo de payloads con claves extra;
- el test previo de “ignorar unknown fields” queda removido o actualizado.

Prioridad: `High`

Gate: `BE-03`

### BE03-T02 - Rechazar claves extra en POST /matches/:matchId/result/manual con manualMatchResultBodySchema estricto

Objetivo:
- convertir el body de `POST /matches/:matchId/result/manual` en un contrato cerrado que solo acepta los tres campos documentados.

Incluye:
- cambio de schema;
- test de rechazo por claves extra;
- alineacion documental.

Decisiones tomadas:
- `manualMatchResultBodySchema` sera `.strict()`;
- solo se aceptan `homeGoals`, `awayGoals` y `justification`;
- cualquier otra clave devuelve `400 validation_error`.

No incluye:
- cambios a reglas de negocio del resultado;
- cambios de scoring.

Criterios de aceptacion:
- el schema de body es estricto;
- existe test que envia campos extra y espera `400`;
- OpenAPI queda alineado con el contrato final.

Prioridad: `High`

Gate: `BE-03`

### BE07-T01 - Crear el indice SQL Pick_matchId_idx sobre Pick(matchId)

Objetivo:
- añadir un indice dedicado para resolver consultas por `matchId` sobre la tabla `Pick`.

Incluye:
- migracion SQL versionada;
- actualizacion de schema/snapshot si aplica.

Decisiones tomadas:
- nombre del indice: `Pick_matchId_idx`;
- no reemplaza el unique compuesto existente;
- se agrega como indice adicional.

No incluye:
- rediseño de queries;
- benchmarking formal.

Criterios de aceptacion:
- existe migracion con `CREATE INDEX "Pick_matchId_idx" ON "Pick"("matchId");`
- el repo refleja el cambio final en schema/snapshot si aplica;
- el unique compuesto actual permanece intacto.

Prioridad: `High`

Gate: `BE-07`

### BE07-T02 - Crear los indices SQL Pick_createdAt_idx y AuditEvent_createdAt_idx

Objetivo:
- añadir los dos indices de timestamp requeridos para paginacion y consultas operativas por fecha de creacion.

Incluye:
- migracion SQL para `Pick`;
- migracion SQL para `AuditEvent`.

Decisiones tomadas:
- crear `Pick_createdAt_idx` sobre `Pick(createdAt)`;
- crear `AuditEvent_createdAt_idx` sobre `AuditEvent(createdAt)`;
- no agregar indices compuestos extras en este ticket.

No incluye:
- tuning adicional de otras tablas;
- cambios de UI o tooling de auditoria.

Criterios de aceptacion:
- existe migracion con ambos indices;
- los nombres exactos son `Pick_createdAt_idx` y `AuditEvent_createdAt_idx`;
- el ticket deja explicitos los casos de uso operativos de esos indices.

Prioridad: `High`

Gate: `BE-07`

### BE09-T01 - Sustituir la allowlist hard-coded de CORS por CORS_ALLOWED_ORIGINS

Objetivo:
- eliminar del bootstrap de Express la lista fija de origenes y leerla desde `CORS_ALLOWED_ORIGINS`.

Incluye:
- nueva configuracion de entorno;
- validacion al arranque;
- tests de configuracion.

Decisiones tomadas:
- nueva variable: `CORS_ALLOWED_ORIGINS`;
- formato: lista separada por comas;
- en `production`, ausencia de la variable hace fallar el arranque;
- en `development`, si no existe la variable se permiten defaults locales controlados;
- defaults locales de `development` se preservan exactamente como estan hoy:
  - `http://localhost:5173`
  - `http://127.0.0.1:5173`
  - `http://localhost:8080`
- la logica vive en configuracion central, no incrustada en `createApp`.
- parsing centralizado en `env.ts` (`split`, `trim`, `filter`) y `createApp` consume `string[]` ya saneado.
- rename de variable en runtime y config: `CORS_ORIGIN` -> `CORS_ALLOWED_ORIGINS`.

No incluye:
- refactor completo de bootstrap;
- cambios de proxy o infraestructura externa.

Criterios de aceptacion:
- `createApp` deja de tener allowlist hard-coded;
- `env.ts` valida y expone `CORS_ALLOWED_ORIGINS`;
- existe test unitario de `parseEnv` que cubre:
  - `production` sin `CORS_ALLOWED_ORIGINS` => falla startup;
  - `development` sin variable => usa defaults locales;
  - variable presente => parsea correctamente a lista de origenes;
- existe test HTTP de integracion ligero que valida comportamiento CORS en runtime
  (origen permitido vs no permitido);
- `.env.example` documenta la variable.

Prioridad: `High`

Gate: `BE-09`

### BE08-T01 - Eliminar authorization, cookie y set-cookie del output de logs estructurados

Objetivo:
- impedir que headers sensibles aparezcan en el output estructurado de logs de request y error.

Incluye:
- ajuste de configuracion del logger;
- prueba automatizada de ausencia de esos headers en logs.

Decisiones tomadas:
- redactar `req.headers.authorization`, `authorization`, `req.headers.cookie`, `cookie`, `res.headers.set-cookie` y `set-cookie`;
- modo de redaccion: `remove: true`;
- no se permite persistir valores parciales.

No incluye:
- rediseño total del pipeline de observabilidad.

Criterios de aceptacion:
- la configuracion del logger incluye todos los paths definidos;
- existe test que verifica ausencia de esos campos en request log y error log;
- el comportamiento final elimina completamente esos valores del output.

Prioridad: `Medium`

Gate: `BE-08`

### BE08-T02 - Verificar por test que password, newPassword y currentPassword no se loggean

Objetivo:
- convertir en regla automatizada la no exposicion de campos tipo password en logs estructurados.

Incluye:
- prueba dedicada sobre output estructurado del logger.

Decisiones tomadas:
- se cubren al menos `password`, `newPassword` y `currentPassword`;
- la validacion aplica tanto a flujo exitoso como a flujo con error;
- el test falla si cualquiera de esos campos aparece textual en logs.

No incluye:
- creacion de endpoints de password nuevos;
- cambios de producto.

Criterios de aceptacion:
- existe test automatizado dedicado;
- cubre flujo exitoso y flujo con error;
- demuestra ausencia textual de esos campos en logs emitidos.

Prioridad: `Medium`

Gate: `BE-08`

### BE07-T03 - Documentar rollback de migraciones y recuperacion DB en docs/runbooks/db-rollback.md

Objetivo:
- dejar en una ruta fija del repo el procedimiento minimo de rollback y recuperacion de base de datos para incidentes de deploy.

Incluye:
- documento versionado;
- enlace desde `README.md`.

Decisiones tomadas:
- ruta obligatoria: `docs/runbooks/db-rollback.md`;
- el documento debe incluir restore, rollback compatible, validaciones post-recuperacion y criterio de fin;
- no se resolvera con notas dispersas en PRs o tickets.

No incluye:
- automatizacion completa del rollback;
- simulacro operativo.

Criterios de aceptacion:
- existe `docs/runbooks/db-rollback.md`;
- `README.md` enlaza el runbook;
- el runbook contiene precondiciones, pasos, validaciones posteriores y criterio de cierre.

Prioridad: `Medium`

Gate: `BE-07`
