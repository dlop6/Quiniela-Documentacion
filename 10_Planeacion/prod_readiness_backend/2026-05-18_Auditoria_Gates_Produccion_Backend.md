# Auditoria de Gates de Produccion Backend

Fecha: `2026-05-18`

Repo backend contrastado: `dlop6/QuinielaBackend`

Branch / ref contrastada: `main` en `340e369105be36c12d3f8e6837b49f2f584c3912`

Documento de origen contrastado:
- `deep-research-report (2).md`

## Objetivo

Dejar documentados, dentro del repositorio de documentacion, los hallazgos de readiness de produccion para backend despues de contrastar el reporte inicial contra el codigo real de `QuinielaBackend/main`.

## Alcance

Incluye:
- contraste estatico del reporte inicial contra el codigo backend versionado;
- validacion de evidencia visible en rutas, dominio, migraciones, configuracion y tests;
- decision documental sobre que hallazgos se sostienen, cuales requieren matiz y cuales ya tienen base parcial en el repo.

No incluye:
- ejecucion de tests;
- validacion del proyecto Supabase remoto;
- validacion de infraestructura o secretos desplegados fuera del repo;
- auditoria de frontend;
- cierre operativo de produccion.

## Veredicto Ejecutivo

Con la evidencia versionada hoy en `QuinielaBackend/main`, no se recomienda cerrar produccion de backend todavia.

Los riesgos mas serios confirmados en codigo son:
- ausencia de evidencia versionada de `RLS` y `policies` para tablas expuestas por Supabase;
- integridad de picks dependiente de tiempo y `pickWindowClosedAt`, pero no de `match.status`;
- integracion de resultados externos sin retry con backoff visible para fallos transitorios;
- separacion no efectiva entre `ADMIN` y `SUPER_ADMIN` para acciones administrativas;
- `CORS` hard-coded en bootstrap en lugar de configuracion por ambiente.

La parte del reporte original sobre logging requiere matiz: el backend actual si redacta `authorization`, por lo que esa area no esta tan verde como el reporte sugeria.

## Resultado por Gate

| Gate | Veredicto | Decision documental |
| --- | --- | --- |
| `BE-01` | parcial | Se sostiene el hallazgo de separacion insuficiente `ADMIN` vs `SUPER_ADMIN` y rate limiting incompleto en endpoints admin sensibles. |
| `BE-02` | fallida y bloqueante | Se sostiene completamente. Es uno de los hallazgos mas solidos del analisis. |
| `BE-03` | parcial | Se sostiene. Hay validacion con Zod, pero contratos no estrictos en endpoints clave. |
| `BE-04` | parcial y bloqueante | Se sostiene. El lock de picks no toma `match.status` como condicion de cierre. |
| `BE-05` | mayormente solida | Se mantiene como la zona mas madura del repo en esta auditoria. |
| `BE-06` | parcial y bloqueante | Se sostiene. Existe sync/auditoria/modelado, pero no retry/backoff visible. |
| `BE-07` | parcial | Se sostiene en lo principal: faltan indices concretos y runbook versionado. |
| `BE-08` | parcial con base buena | Se matiza. Hay mejor base de logging de la que sugeria el reporte, pero falta cerrar redaccion sensible y pruebas dedicadas. |
| `BE-09` | parcial | Se sostiene. La base de configuracion existe, pero `CORS` sigue hard-coded. |

## Hallazgos Confirmados

### 1. RLS y policies no estan cerrados en el repo versionado

Se confirmo evidencia de exposicion del esquema `public` en configuracion Supabase y no se encontro evidencia versionada de `ENABLE ROW LEVEL SECURITY` ni `CREATE POLICY` en migraciones.

Impacto:
- brecha de defensa en profundidad;
- gate de produccion bloqueada;
- dependencia excesiva en el backend como unica barrera.

Decision:
- este hallazgo se considera `Blocker`.

### 2. El lock de picks no usa `match.status`

La logica actual de `isMatchPickWindowLocked` depende de:
- `pickWindowClosedAt !== null`
- tiempo relativo al kickoff

No usa `match.status` como condicion adicional de cierre.

Impacto:
- un partido no `PROGRAMADO` podria quedar protegido solo por tiempo y no por estado real;
- la integridad funcional no coincide con el criterio de gate definido.

Decision:
- este hallazgo se considera `Blocker`.

### 3. `ADMIN` y `SUPER_ADMIN` no estan separados funcionalmente

El rol `SUPER_ADMIN` existe en dominio y datos, pero el backend actual no define una superficie adicional ni restricciones diferenciadas claras para acciones administrativas sobre otras cuentas administrativas.

Impacto:
- gobernanza insuficiente para operaciones sensibles;
- control administrativo mas amplio de lo necesario.

Decision:
- este hallazgo se considera `High`, no `Blocker` por si solo, pero debe resolverse antes de cierre duro de produccion.

### 4. Rate limiting incompleto en endpoints administrativos sensibles

Se confirmo rate limiting para registro, pero no para:
- `POST /matches/:matchId/result/manual`
- `POST /matches/:matchId/result/sync`

Impacto:
- superficie administrativa sin control de abuso equivalente;
- mayor riesgo operativo y de errores disparados manualmente.

Decision:
- este hallazgo se considera `High`.

### 5. Resultados externos sin retry/backoff visible

El provider HTTP actual:
- identifica `429`;
- identifica errores del provider;
- traduce a `external_dependency_error`;
- pero no muestra reintentos ni backoff para fallos transitorios.

Impacto:
- menor resiliencia frente a dependencias externas;
- recuperacion manual innecesaria ante fallos temporales.

Decision:
- este hallazgo se considera `Blocker`.

### 6. Contratos de entrada no estrictos en endpoints clave

Se confirmo que:
- `POST /users` no usa schema estricto;
- `POST /matches/:matchId/result/manual` no usa schema estricto;
- existe test que documenta ignorar `role` en payload de registro en lugar de rechazarlo.

Impacto:
- contratos mas permisivos de lo deseado;
- superficie de API menos predecible y menos defensiva.

Decision:
- este hallazgo se considera `High`.

### 7. `CORS` hard-coded

El bootstrap de Express contiene una allowlist hard-coded de localhost/127.0.0.1 en lugar de configuracion por ambiente.

Impacto:
- riesgo de deploy defectuoso;
- menor mantenibilidad;
- configuracion operacional incompleta.

Decision:
- este hallazgo se considera `High`.

### 8. Indices y runbook de rollback incompletos

Se confirmo ausencia de:
- indice standalone para `Pick.matchId`;
- indices dedicados por `createdAt` en `Pick` y `AuditEvent`;
- runbook versionado de rollback/recuperacion basica en el repo.

Impacto:
- menor soporte para operacion, paginacion y recuperacion;
- readiness de produccion incompleta.

Decision:
- este hallazgo se considera `High` para indices y `Medium` para runbook, pero ambos quedan dentro del backlog de cierre.

## Hallazgos que Requieren Matiz

### Logging y redaccion sensible

El reporte inicial fue conservador aqui. El backend actual si muestra una base mejor:
- redaccion explicita de `authorization`;
- request ID;
- logging estructurado;
- error handler centralizado.

Lo que sigue abierto no es la ausencia total de hardening, sino:
- falta de redaccion confirmada para `cookie` y `set-cookie`;
- falta de prueba dedicada para evitar fuga de headers/campos sensibles en logs.

Decision:
- `BE-08` no se trata como hallazgo desmentido;
- se trata como hallazgo real, pero mas acotado que en el reporte inicial.

## Riesgos Reales de Salida a Produccion

Si el backend saliera a produccion en el estado versionado auditado, los riesgos mas relevantes serian:
- acceso a datos sin evidencia versionada de `RLS/policies`;
- guardado de picks sin segunda barrera por estado real del partido;
- dependencia de resultados externos con recuperacion debil ante fallos transitorios;
- control administrativo sin separacion efectiva entre `ADMIN` y `SUPER_ADMIN`;
- configuracion de `CORS` no gobernada por ambiente.

## Decision de Backlog

Todos los hallazgos accionables de este documento se traducen en tickets cerrados de implementacion en:

- [2026-05-18_Jira_Tickets_Gates_Produccion_Backend.md](C:/Users/djlop/OneDrive/DIEGO/UVG/2026/primer%20semestre/Proyectos/Quiniela-Documentacion/10_Planeacion/prod_readiness_backend/2026-05-18_Jira_Tickets_Gates_Produccion_Backend.md)

## Fuentes

- `deep-research-report (2).md`
- `QuinielaBackend/main` contrastado a `2026-05-18`
- `10_Planeacion/templates/Jira_Ticket_Template.md`
