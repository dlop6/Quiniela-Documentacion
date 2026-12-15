# Sprint 7 Planning and Jira Ticket Drafts (Playbook-Based)

## Reality Snapshot

Fecha: 2026-05-14

Repos y refs auditadas:
- Backend snapshot auditado: `QuinielaBackend/origin-main` (`92fd9a1`)
- Frontend snapshot auditado: `quinielahoras/origin-main` (`f0f129c`)
- Frontend working branch adicional auditada: `quinielahoras/anggie` (`8a5cb44`)
- Docs snapshot auditado: `Quiniela-Documentacion/main` (`3630bb0`)
- Jira snapshot auditado: proyecto `QH`, board 34, issues `QH-75`, `QH-77`, `QH-124` a `QH-158`

Hechos confirmados en código:
- Backend ya tiene dominio y endpoints reales de `PaymentProof`:
  - `GET /payments/proofs`
  - `POST /payments/proofs`
  - `PATCH /payments/proofs/:paymentProofId/review`
- Backend ya persiste metadata de evidencia:
  - `storageKey`
  - `fileName`
  - `mimeType`
  - `fileSizeBytes`
  - `fileHash`
- Backend ya implementa transición administrativa:
  - `APROBADO -> ACTIVO`
  - `RECHAZADO -> RECHAZADO`
- Backend ya tiene cobertura fuerte de payments/activation en `qh-75` y baseline de auditoría/logging en `qh-77`.
- Frontend sí tiene pantallas de activación e instrucciones de pago, pero la subida de comprobante sigue siendo local/mock:
  - `UploadProof.tsx` solo valida y guarda `File` en estado local.
  - `ActivationStatusPage.tsx` muestra botón “Enviar Verificación” sin upload real ni llamada a backend.
- Frontend admin sigue conectado a rutas legacy de usuarios:
  - `POST /admin/users/:id/approve`
  - `POST /admin/users/:id/reject`
  y no al flujo real de `PaymentProof`.

Hechos confirmados en Jira:
- `QH-75` está `Done`.
- `QH-77` está `Done`.
- `QH-147` a `QH-158` aparecen cerrados o avanzados como trabajo real de Sprint 6.
- La épica `QH-124` de Supabase Auth sigue abierta en Jira.

Unverified:
- El usuario indicó que Supabase ya fue mergeado en frontend y backend.
- Las refs `origin/main` auditadas no cierran esa historia completamente:
  - frontend `origin/main` todavía muestra `useLogin` legacy a `/auth/login`
  - backend `origin/main` muestra `schema` con `supabaseId`, pero código de auth/users todavía tiene drift legacy
- Para esta planeación no se inventa closure de ese punto. Se trata como riesgo abierto de repositorio/documentación, no como feature nueva confirmada.

Cambio explícito de producto que sí redefine el slice:
- Sprint 7 ya no planifica Google Forms.
- El slice de comprobantes se redefine a flujo integrado con `Supabase Storage`.

## Backend Capability Audit

| Capability | Status | Evidence | Notes |
| --- | --- | --- | --- |
| Auth migration on audited `main` | `present but risky` | `prisma/schema.prisma` vs `src/modules/users/domain/user-account.ts` vs `src/modules/auth/http/routes.ts` | Hay drift real entre schema y runtime. |
| Payment proof core API | `functionally present` | `src/modules/payments/http/routes.ts`, `payments-service.ts`, tests `qh-75` | Registro, cola y review ya existen. |
| Payment proof persistence model | `functionally present` | `prisma/schema.prisma` `PaymentProof` | Modelo base suficiente para storage-backed proof. |
| Storage-backed proof validation contract | `partial` | `src/modules/payments/http/schemas.ts` | Valida metadata, pero sigue orientado a PNG/JPEG/PDF y 5 MB; no está cerrado para flujo final con Supabase Storage. |
| Secure evidence retrieval for admin review | `not present` | no endpoint de signed read o proxy de evidencia | Admin frontend hoy no tiene contrato real para abrir evidencia privada. |
| Public error taxonomy on auth/payments | `partial` | `AppError`, rutas de auth/payments, pruebas existentes | Hay códigos reales, pero no un hardening explícito de superficie pública v1. |
| Sensitive log redaction on auth/payments | `partial` | logging presente en auth/payments | Existe logging, pero no está verificado ni cerrado contra fuga de tokens/evidencia. |
| E2E activation validation artifact | `partial` | tests backend fuertes; no evidencia cross-repo integrada | Falta validación de punta a punta con frontend real. |

## Frontend Capability Audit

| Capability | Status | Evidence | Notes |
| --- | --- | --- | --- |
| Supabase auth on audited `origin/main` | `not present` | `origin/main:apps/web/src/modules/auth/hooks/useLogin.ts` | Sigue login legacy. |
| Supabase auth on working branch `anggie` | `functionally present` | `apps/web/src/modules/auth/hooks/useLogin.ts`, `supabaseClient.ts` | Existe en branch de trabajo, no verificado en `main` auditado. |
| Payment instructions UI | `functionally present` | `PaymentInstructionsPage.tsx` | Pantalla visible y usable. |
| Activation status UI | `partial` | `ActivationStatusPage.tsx` | Estados visibles existen, pero el flujo de upload sigue mock. |
| Proof upload UI shell | `partial` | `UploadProof.tsx` | Selector/drag-and-drop local, sin upload real ni submit de metadata. |
| Submit proof to backend | `not present` | no consumo de `/payments/proofs` en frontend | Gap real de Sprint 7. |
| Admin proof review with real queue | `not present` | `adminEndpoints.ts`, `useAdminUsers.ts`, `AdminUsersPage.tsx` | Sigue flujo legacy por usuario, no por `PaymentProof`. |
| Activation copy consistency | `partial` | `PaymentInstructionsPage.tsx`, `ActivationStatusPage.tsx` | Mensajes existen, pero todavía no reflejan flujo real de comprobante integrado. |
| Accessibility baseline on activation/admin review | `partial` | pantallas existentes | Hay buena base visual, pero no checklist mínimo ni hardening explícito. |

## Absorption Matrix

| Capability | Roadmap Sprint Owner | Backend Status | Frontend Status | Jira Status | Documentation Status | Absorbed Early | Needs Hardening | Recommended Action |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Payments activation base | Sprint 2 | functionally present | partial | `QH-75 Done` | declared | yes | yes | no crear feature duplicada; construir solo gaps de integración real |
| Audit/logging/testing baseline | Sprint 2 | functionally present | n/a | `QH-77 Done` | declared | yes | yes | crear hardening puntual, no ticket genérico baseline |
| Supabase auth migration | outside original Sprint 7 feature scope | present but risky | present but risky / unverified | epic abierta | mixed | no | yes | no asumir closure; tratar como riesgo de repositorio/contrato |
| Google Forms proof flow | Sprint 7 old plan | not present | not present | no absorbido | old decision still documented | no | no | sacar completamente del sprint actual |
| Integrated proof upload with Supabase Storage | Sprint 7 current product change | partial | not present | no ticket específico | not documented yet | no | yes | nuevo build Sprint 7 |
| Admin secure review of private proof evidence | Sprint 7 | not present | not present | no ticket específico | not documented yet | no | yes | nuevo build Sprint 7 |
| Activation status visibility and copy | Sprint 7 | partial support | partial | no ticket específico | declared | no | yes | frontend hardening Sprint 7 |
| Accessibility minimum on activation flow | Sprint 7 | n/a | partial | no ticket específico | declared | no | yes | frontend hardening Sprint 7 |
| Cross-repo activation E2E validation | Sprint 7 | partial | partial | no ticket específico | declared by roadmap goal | no | yes | cross-repo validation Sprint 7 |

## Boundary Statement

Incluye Sprint 7:
- flujo integrado de comprobante usando `Supabase Storage`
- cierre del contrato backend para evidencia almacenada privadamente
- acceso administrativo seguro a la evidencia para revisión real
- conexión frontend real de:
  - upload
  - submit metadata
  - cola/admin review
  - cambio visible de estado
- hardening puntual de errores públicos y logging sensible en auth/payments
- baseline mínimo de accesibilidad y estados visibles en activación
- validación end-to-end del flujo crítico de activación

Excluye Sprint 7:
- Google Forms
- features nuevas de scoring, leaderboard, calendario o picks
- refactor general de storage como servicio transversal para todo el sistema
- social login, OAuth o nuevas capacidades de auth fuera del cierre mínimo
- rediseño total del admin o de la UI pública

Explícitamente diferido a Sprint 8:
- feature freeze
- triage final de bugs
- rehearsal operativa amplia
- trabajo post-release o nice-to-have de UX

Open / Unverified:
- estado real de merge de Supabase Auth en `main` backend/frontend según refs auditadas

## Backlog Candidate

### Backend Build

1. `QH-XX01` - Cerrar contrato backend de comprobantes para Supabase Storage privado
2. `QH-XX02` - Exponer acceso administrativo temporal a evidencia privada de comprobantes

### Backend Hardening

3. `QH-XX03` - Estandarizar errores públicos en superficie auth vigente
4. `QH-XX04` - Estandarizar errores públicos en superficie payments de activación
5. `QH-XX05` - Redactar datos sensibles en logs de auth y payments

### Frontend Build

6. `QH-XX06` - Implementar subida real de comprobante a Supabase Storage y registro en backend
7. `QH-XX07` - Conectar revisión administrativa al flujo real de PaymentProof

### Frontend Hardening

8. `QH-XX08` - Unificar estados visibles y copy del flujo real de activación
9. `QH-XX09` - Aplicar baseline mínimo de accesibilidad en activación y revisión de comprobantes

### Cross-Repo Contract Validation

10. `QH-XX10` - Validar flujo end-to-end de activación con comprobante integrado

### Infra / Operación (Simple)

11. `QH-XX11` - Configurar Resend como SMTP en Supabase Auth
12. `QH-XX12` - Comprar y configurar dominio operativo del proyecto

## Dependency Map

- `QH-XX01` blocks `QH-XX06`
- `QH-XX02` blocks `QH-XX07`
- `QH-XX06` blocks `QH-XX10`
- `QH-XX07` blocks `QH-XX10`
- `QH-XX08` blocks `QH-XX10`
- `QH-XX09` can run in parallel with `QH-XX08`
- `QH-XX03`, `QH-XX04` and `QH-XX05` run in parallel

Concrete reason for each dependency:
- `QH-XX06` depends on `QH-XX01` because frontend cannot submit metadata until backend contract closes MIME, size, storageKey and accepted payload.
- `QH-XX07` depends on `QH-XX02` because admin cannot review private evidence without a real read contract.
- `QH-XX10` depends on `QH-XX06` and `QH-XX07` because E2E requires both participant upload and admin resolution.
- `QH-XX10` depends on `QH-XX08` because the validation target includes visible state and user-facing activation outcomes.
- `QH-XX11` can run in parallel with all backend/frontend tickets.
- `QH-XX12` can run in parallel with all backend/frontend tickets.

## Jira Epic Mapping (Existing Epics, No Duplicates)

Validated in Jira project `QH` via MCP (JQL): existing epics include `QH-55`, `QH-58`, and `QH-124`.

Ticket to Epic mapping:
- `QH-XX01` -> `QH-55` (`E4 Payments and Activation`)
- `QH-XX02` -> `QH-55` (`E4 Payments and Activation`)
- `QH-XX03` -> `QH-58` (`E7 QA, Accessibility, and Hardening`)
- `QH-XX04` -> `QH-58` (`E7 QA, Accessibility, and Hardening`)
- `QH-XX05` -> `QH-58` (`E7 QA, Accessibility, and Hardening`)
- `QH-XX06` -> `QH-55` (`E4 Payments and Activation`)
- `QH-XX07` -> `QH-55` (`E4 Payments and Activation`)
- `QH-XX08` -> `QH-55` (`E4 Payments and Activation`)
- `QH-XX09` -> `QH-58` (`E7 QA, Accessibility, and Hardening`)
- `QH-XX10` -> `QH-55` (`E4 Payments and Activation`)
- `QH-XX11` -> `QH-124` (`Migración de autenticación propia a Supabase Auth`)
- `QH-XX12` -> `QH-55` (`E4 Payments and Activation`)

Jira creation metadata policy:
- assignee: none (`Unassigned`)
- links: only real `Blocks` dependencies from Dependency Map
- no new epic creation for Sprint 7 ticket load

---

## Ticket Drafts

## QH-XX01 - Cerrar contrato backend de comprobantes para Supabase Storage privado

### Objetivo
Cerrar el contrato backend oficial para registrar comprobantes almacenados en `Supabase Storage`, sin multipart ni Google Forms, reutilizando `POST /payments/proofs` como endpoint único de persistencia.

### Incluye
- `backend`: ajustar `PaymentProofSubmitRequest` vigente al flujo integrado final.
- `backend`: cerrar validaciones exactas de MIME, tamaño y `storageKey`.
- `backend`: fijar patrón canónico de `storageKey` para comprobantes.
- `backend`: documentar el contrato actualizado en OpenAPI.
- `testing`: actualizar pruebas unitarias e integración de payments para el nuevo contrato.

### Criterios tecnicos
- Fuente funcional de verdad: `QuinielaBackend/src/modules/payments/http/schemas.ts`, `payments-service.ts` y `prisma/schema.prisma`.
- El endpoint oficial sigue siendo `POST /payments/proofs`.
- No se crea endpoint `forms-ingest`.
- No se agrega upload multipart al backend en este ticket.
- El upload binario ocurre fuera del backend; este endpoint solo registra metadata de un objeto ya subido.
- Payload obligatorio final:
  - `acceptedTerms: true`
  - `termsVersion: string` no vacío
  - `storageKey: string` no vacío
  - `fileName: string` no vacío
  - `mimeType: "image/webp"`
  - `fileSizeBytes: integer`, `>= 1`, `<= 3145728`
  - `fileHash: string` no vacío
- Regla cerrada de formatos:
  - input usuario permitido en frontend: `image/jpeg`, `image/png`, `image/webp`
  - formato persistido/registrado en backend: solo `image/webp`
- Regla cerrada de tamaño:
  - tamaño final persistido: máximo `3 MB`
- Regla cerrada de `storageKey`:
  - patrón obligatorio: `payment-proofs/{userId}/{yyyy}/{mm}/{uuid}.webp`
  - debe empezar con prefijo `payment-proofs/`
  - debe terminar en `.webp`
  - no puede contener espacios en blanco al inicio o fin
  - `userId` del path debe coincidir con el usuario autenticado
- `application/pdf` deja de ser formato aceptado para nuevos registros de comprobante.
- Payload inválido debe responder `400 validation_error`.
- Si existe comprobante `PENDIENTE` previo del mismo usuario: `409 conflict`.
- Timeouts/reintentos storage para validación de existencia del objeto:
  - timeout por intento: `5000 ms`
  - máximo reintentos: `1`
  - solo reintentar en fallas transientes (`timeout`, `5xx`, `network`)
  - no reintentar en `404` de objeto inexistente ni en errores de validación de payload
- Política de logs obligatoria:
  - no loggear `Authorization` completo
  - no loggear `fileHash` completo
  - no loggear contenido binario ni base64
  - permitido: `paymentProofId`, `userId`, `storageKey` truncado

### Fuentes documentales
- `QuinielaBackend/src/modules/payments/http/schemas.ts`
- `QuinielaBackend/src/modules/payments/application/payments-service.ts`
- `QuinielaBackend/prisma/schema.prisma`
- `QuinielaBackend/docs/api/openapi.yaml`

### No incluye
- signed upload URLs
- lectura administrativa de evidencia
- cambios de estado funcional

### Criterios de aceptacion
- `POST /payments/proofs` acepta solo metadata final alineada al flujo `Supabase Storage`.
- `mimeType` distinto de `image/webp` o tamaño `> 3 MB` devuelve `400 validation_error`.
- `storageKey` fuera del patrón canónico devuelve `400 validation_error`.
- objeto inexistente en storage devuelve `404 not_found` y falla operacional de storage devuelve `500 internal_error`.
- OpenAPI refleja exactamente el contrato final.

---

## QH-XX02 - Exponer acceso administrativo temporal a evidencia privada de comprobantes

### Objetivo
Permitir que una cuenta administrativa pueda abrir la evidencia privada de un comprobante sin exponer el bucket públicamente ni mover la autorización al cliente.

### Incluye
- `backend`: crear endpoint administrativo para obtener acceso temporal a una evidencia de `PaymentProof`.
- `backend`: validar permisos administrativos activos.
- `backend`: usar integración de `Supabase Storage` para generar acceso temporal de lectura.
- `testing`: pruebas de permiso, no encontrado y respuesta válida.

### Criterios tecnicos
- Fuente funcional de verdad: `QuinielaBackend/src/modules/payments/http/routes.ts` y modelo `PaymentProof`.
- Endpoint oficial: `GET /payments/proofs/:paymentProofId/access`
- Autorización:
  - requiere `requireAuthenticatedUser`
  - requiere `requireAdministrativeUser`
- Si `paymentProofId` no existe: `404 not_found`
- Si el comprobante existe pero la evidencia asociada no puede resolverse en storage: `404 not_found`
- Si storage responde fallo operacional al firmar URL: `500 internal_error`
- Response final obligatoria:
  - `paymentProofId: string`
  - `storageKey: string`
  - `accessUrl: string`
  - `expiresInSeconds: 300`
- La URL emitida es temporal y solo de lectura.
- El bucket de comprobantes se trata como privado.
- Este ticket no mueve `storageKey` al frontend como URL pública permanente.
- Rate limit por ruta:
  - `GET /payments/proofs/:paymentProofId/access`: `60 req/min` por `userId`
  - exceso: `429 too_many_requests`
- Timeouts/reintentos storage para firmado:
  - timeout por intento: `5000 ms`
  - máximo reintentos: `1` en fallas transientes

### Fuentes documentales
- `QuinielaBackend/src/modules/payments/http/routes.ts`
- `QuinielaBackend/src/modules/payments/domain/payment-proof.ts`
- `QuinielaBackend/src/modules/payments/infrastructure/README.md`

### No incluye
- upload directo
- review admin
- descarga pública

### Criterios de aceptacion
- Un admin activo puede obtener una URL temporal para revisar evidencia.
- Un usuario no admin recibe `403 forbidden`.
- Un `paymentProofId` inexistente recibe `404 not_found`.
- El contrato siempre retorna `expiresInSeconds: 300`.
- No se expone URL pública permanente de evidencia en ninguna respuesta.

---

## QH-XX03 - Estandarizar errores públicos en superficie auth vigente

### Objetivo
Cerrar el set mínimo de errores públicos en auth para la superficie realmente expuesta en el backend auditado.

### Incluye
- `backend`: mapear códigos públicos canónicos en auth.
- `testing`: cubrir casos negativos mínimos en rutas/middlewares auth.

### Criterios tecnicos
- Fuente funcional de verdad: middleware y guards de `QuinielaBackend/src/modules/auth/http`.
- Superficie mínima obligatoria:
  - `GET /auth/me`
  - `requireAuthenticatedUser`
  - `requirePlayableUser`
  - `requireAdministrativeUser`
- Códigos públicos cerrados:
  - `authentication_required`
  - `forbidden`
  - `validation_error`
  - `invalid_state`
  - `conflict`
- Casos mínimos:
  1. sin `Authorization` => `401 authentication_required`
  2. bearer inválido => `401 authentication_required`
  3. usuario sin permiso admin en ruta admin => `403 forbidden`
  4. usuario no `ACTIVO` en ruta jugable => `403 forbidden`
- No exponer stack traces ni detalles internos del verifier/token service vigente.
- Rate limit auth:
  - `GET /auth/me`: `120 req/min` por `userId` autenticado
  - requests sin auth válida: `120 req/min` por `ip`
  - exceso: `429 too_many_requests`

### Fuentes documentales
- `QuinielaBackend/src/modules/auth/http/routes.ts`
- `QuinielaBackend/src/modules/auth/http/middleware.ts`
- `QuinielaBackend/src/shared/errors`

### No incluye
- migrar auth nuevamente
- rediseñar proveedor de autenticación

### Criterios de aceptacion
- `GET /auth/me` sin token o con token inválido devuelve `401 authentication_required`.
- Una ruta admin con usuario no admin devuelve `403 forbidden`.
- Una ruta jugable con usuario no `ACTIVO` devuelve `403 forbidden`.
- Los tests de auth negativos validan explícitamente `status` y `error.code` esperado.

---

## QH-XX04 - Estandarizar errores públicos en superficie payments de activación

### Objetivo
Cerrar el set mínimo de errores públicos para el flujo de comprobantes y review administrativa.

### Incluye
- `backend`: validar y documentar taxonomía de errores en payments.
- `testing`: cubrir payload inválido, invalid state, conflict, forbidden y not found.

### Criterios tecnicos
- Fuente funcional de verdad: rutas, schemas y service de `QuinielaBackend/src/modules/payments`.
- Superficie mínima obligatoria:
  - `POST /payments/proofs`
  - `GET /payments/proofs` (cola admin con paginación)
  - `PATCH /payments/proofs/:paymentProofId/review`
  - `GET /payments/proofs/:paymentProofId/access`
- Códigos públicos cerrados:
  - `validation_error`
  - `forbidden`
  - `invalid_state`
  - `conflict`
  - `not_found`
  - `internal_error`
- Casos mínimos:
  1. payload inválido en submit => `400 validation_error`
  2. usuario no `PENDIENTE` en submit => `400 invalid_state`
  3. pendiente existente => `409 conflict`
  4. review `RECHAZADO` sin `reviewReason` => `400 validation_error`
  5. review de comprobante ya resuelto => `409 conflict`
  6. acceso a evidencia sin permiso admin => `403 forbidden`
- Contrato de paginación obligatorio en `GET /payments/proofs`:
  - query params: `limit`, `offset`
  - `limit` default: `50`
  - `limit` máximo: `100`
  - `offset` mínimo: `0`
  - formato inválido: `400 validation_error`
- Rate limits payments:
  - `POST /payments/proofs`: `5 req/min` por `userId`
  - `PATCH /payments/proofs/:paymentProofId/review`: `30 req/min` por `adminUserId`
  - `GET /payments/proofs`: `60 req/min` por `adminUserId`
  - exceso: `429 too_many_requests`

### Fuentes documentales
- `QuinielaBackend/src/modules/payments/http/routes.ts`
- `QuinielaBackend/src/modules/payments/http/schemas.ts`
- `QuinielaBackend/src/modules/payments/application/payments-service.ts`

### No incluye
- rediseño del dominio payments

### Criterios de aceptacion
- Los endpoints payments usan códigos públicos cerrados y consistentes.
- La suite cubre al menos los seis casos mínimos definidos arriba.
- La cola admin responde con paginación `limit/offset` y límites cerrados.

---

## QH-XX05 - Redactar datos sensibles en logs de auth y payments

### Objetivo
Eliminar fuga de secretos y metadata sensible en logs operativos de auth y activación.

### Incluye
- `backend`: revisar y endurecer logs de auth.
- `backend`: revisar y endurecer logs de payments.
- `testing`: verificación automatizada o reproducible de no fuga.

### Criterios tecnicos
- Fuente funcional de verdad: logging operativo de auth/payments y baseline de pruebas `qh-77`.
- No loggear bearer token completo.
- No loggear refresh token completo.
- No loggear claims completos si contienen datos sensibles.
- No loggear `accessUrl` temporal completo.
- No loggear `fileHash` completo si no es indispensable.
- No loggear evidencia binaria, base64 ni contenido del comprobante.
- Permitido:
  - `paymentProofId`
  - `userId`
  - `storageKey` truncado o controlado
  - fragmentos no reversibles
- Regla cerrada de truncado:
  - token: solo últimos `6` caracteres como huella diagnóstica opcional
  - `storageKey`: máximo `80` caracteres en log
  - `fileHash`: máximo primeros `8` caracteres

### Fuentes documentales
- `QuinielaBackend/src/modules/auth/http/routes.ts`
- `QuinielaBackend/src/modules/payments/http/routes.ts`
- `QuinielaBackend/src/shared/logging`
- `QuinielaBackend/tests/integration/qh-77-audit-logging-testing-baseline.integration.test.ts`

### No incluye
- SIEM externo
- observabilidad avanzada

### Criterios de aceptacion
- No aparecen tokens completos ni URLs temporales completas en logs de auth/payments.
- `fileHash` y `storageKey` se registran solo truncados según regla cerrada del ticket.
- Existe evidencia reproducible en pruebas o script de verificación de no fuga.

---

## QH-XX06 - Implementar subida real de comprobante a Supabase Storage y registro en backend

### Objetivo
Convertir el flujo de “sube tu comprobante” en un flujo real: selección de archivo, normalización a `webp`, upload a `Supabase Storage` y registro de metadata en backend.

### Incluye
- `frontend`: aceptar input `jpg`, `jpeg`, `png`, `webp`.
- `frontend`: convertir/comprimir a `webp` antes del upload.
- `frontend`: subir el archivo final a `Supabase Storage`.
- `frontend`: calcular o obtener metadata final para `POST /payments/proofs`.
- `frontend`: llamar `POST /payments/proofs` al completar el upload.
- `testing`: cubrir éxito, validación y fallo de upload.

### Criterios tecnicos
- Fuente funcional de verdad: contrato backend `POST /payments/proofs` y componentes de activación en frontend.
- El frontend no envía multipart al backend.
- El frontend sube primero el binario a storage y luego registra metadata en backend.
- Formato final subido y registrado: `image/webp`.
- Tamaño máximo final permitido: `3 MB`.
- Si la conversión o compresión no logra `<= 3 MB`, la UI debe bloquear el submit y mostrar error visible.
- Si el upload falla, no se debe llamar `POST /payments/proofs`.
- Si el upload fue exitoso pero el submit backend falla, la UI debe mostrar error recuperable y no asumir activación.
- La UI debe reflejar estado de envío:
  - `idle`
  - `uploading`
  - `submitting`
  - `success`
  - `error`

### Fuentes documentales
- `quinielahoras/apps/web/src/modules/payments/components/UploadProof.tsx`
- `quinielahoras/apps/web/src/modules/payments/pages/ActivationStatusPage.tsx`
- `quinielahoras/apps/web/src/services/supabaseClient.ts`
- `QuinielaBackend/docs/api/openapi.yaml`

### No incluye
- revisión admin
- cambios visuales amplios fuera de activación

### Criterios de aceptacion
- El usuario puede subir un comprobante real y registrarlo en backend.
- El flujo no usa Google Forms.
- La UI muestra error recuperable ante fallo de upload o submit.

---

## QH-XX07 - Conectar revisión administrativa al flujo real de PaymentProof

### Objetivo
Reemplazar el flujo admin legacy de aprobar/rechazar usuarios por un flujo real basado en cola de `PaymentProof`, evidencia privada y resolución trazable.

### Incluye
- `frontend`: consumir `GET /payments/proofs` para la cola pendiente.
- `frontend`: consumir `GET /payments/proofs/:paymentProofId/access` para abrir la evidencia.
- `frontend`: consumir `PATCH /payments/proofs/:paymentProofId/review`.
- `frontend`: pedir `reviewReason` obligatorio al rechazar.
- `frontend`: refrescar cola y estado afectado tras resolver.
- `testing`: cubrir approve, reject y reject sin reason.

### Criterios tecnicos
- Fuente funcional de verdad: endpoints de `PaymentProof` y módulo admin frontend.
- El admin ya no aprueba/rechaza por rutas legacy `/admin/users/:id/approve|reject` dentro del flujo principal de activación.
- La tabla/lista admin debe estar basada en comprobantes pendientes, no solo en usuarios pendientes.
- Cada fila mínima debe mostrar:
  - nombre de usuario
  - email
  - fecha de envío
  - nombre del archivo
  - acción para ver evidencia
  - aprobar
  - rechazar
- Rechazo obliga captura de motivo antes de ejecutar `PATCH`.
- Resolución exitosa invalida y refresca la cola.

### Fuentes documentales
- `quinielahoras/apps/web/src/modules/admin`
- `quinielahoras/apps/web/src/services/endpoints/admin.ts`
- `QuinielaBackend/src/modules/payments/http/routes.ts`

### No incluye
- rediseño completo del admin
- exportación avanzada

### Criterios de aceptacion
- El admin revisa comprobantes reales desde la cola de `PaymentProof`.
- Puede abrir evidencia privada con acceso temporal.
- Puede aprobar o rechazar usando el endpoint real de review.

---

## QH-XX08 - Unificar estados visibles y copy del flujo real de activación

### Objetivo
Alinear la UI de activación al flujo real de comprobante integrado, eliminando mensajes ambiguos o restos del flujo mock.

### Incluye
- `frontend`: ajustar copy de `PaymentInstructionsPage`.
- `frontend`: ajustar copy y transiciones de `ActivationStatusPage`.
- `frontend`: mapear mensajes 1:1 a estados funcionales oficiales.
- `testing`: validar copy y CTA por estado.

### Criterios tecnicos
- Fuente funcional de verdad: estados funcionales oficiales del usuario en producto y pantallas de activación actuales.
- Estados oficiales cerrados:
  - `PENDIENTE`
  - `ACTIVO`
  - `RECHAZADO`
  - `BLOQUEADO`
- No introducir `EN_REVISION` como estado funcional.
- Mensajes obligatorios:
  - subir comprobante no activa automáticamente
  - el comprobante quedará en revisión administrativa
  - rechazo requiere reenviar comprobante nuevo
- CTA por estado:
  - `PENDIENTE`: volver a instrucciones o subir/reintentar comprobante
  - `ACTIVO`: ir a jugar
  - `RECHAZADO`: reenviar comprobante
  - `BLOQUEADO`: contactar soporte

### Fuentes documentales
- `quinielahoras/apps/web/src/modules/payments/pages/PaymentInstructionsPage.tsx`
- `quinielahoras/apps/web/src/modules/payments/pages/ActivationStatusPage.tsx`
- `01_Producto_y_Reglas/tex/01_02_Estados_y_Flujos.tex`

### No incluye
- rediseño visual total

### Criterios de aceptacion
- `PaymentInstructionsPage` y `ActivationStatusPage` muestran copy alineado al flujo real sin referencias a Google Forms o flujo mock.
- Para cada estado (`PENDIENTE`, `ACTIVO`, `RECHAZADO`, `BLOQUEADO`) se muestra el CTA definido en el ticket.
- El mensaje de envío deja explícito que subir comprobante no activa automáticamente la cuenta.

---

## QH-XX09 - Aplicar baseline mínimo de accesibilidad en activación y revisión de comprobantes

### Objetivo
Cerrar el set mínimo de accesibilidad antes de release candidate en las superficies críticas de activación y review admin.

### Incluye
- `frontend`: foco visible y orden de tab correcto.
- `frontend`: etiquetas accesibles en acciones de upload/review.
- `frontend`: feedback visible y legible en errores de upload, submit y review.
- `testing`: checklist mínimo versionado y validado.

### Criterios tecnicos
- Fuente funcional de verdad: pantallas de activación/revisión y checklist mínimo de accesibilidad del sprint.
- Controles clave navegables por teclado:
  - selección de archivo
  - submit de comprobante
  - ver evidencia
  - aprobar
  - rechazar
- Mensajes de error deben ser legibles visualmente y por lector de pantalla cuando aplique.
- No depender solo de color para indicar éxito/error.
- Debe existir checklist mínimo en repo para estas pantallas.

### Fuentes documentales
- `quinielahoras/apps/web/src/modules/payments`
- `quinielahoras/apps/web/src/modules/admin`
- `09_UI_UX`

### No incluye
- auditoría WCAG completa

### Criterios de aceptacion
- El checklist mínimo de accesibilidad queda versionado en el repo y aplicado a activación y revisión admin.
- Navegación por teclado y foco visible quedan verificados en controles críticos.
- Errores de upload/submit/review se muestran con texto visible y no dependen solo de color.

---

## QH-XX10 - Validar flujo end-to-end de activación con comprobante integrado

### Objetivo
Validar el flujo crítico completo desde registro/autenticación hasta activación final usando el nuevo comprobante integrado con `Supabase Storage`.

### Incluye
- `backend`: validar integración de auth, payments y estado funcional.
- `frontend`: validar consumo real de upload, submit, estado y review.
- `testing`: dejar evidencia reproducible del flujo completo.

### Criterios tecnicos
- Fuente funcional de verdad: contrato backend de `PaymentProof` y flujos frontend de activación/admin.
- Camino mínimo obligatorio:
  1. usuario autenticado y `PENDIENTE`
  2. ve instrucciones de pago
  3. sube comprobante real
  4. backend registra `PaymentProof` `PENDIENTE`
  5. admin abre evidencia privada
  6. admin resuelve `APROBADO` o `RECHAZADO`
  7. estado visible del usuario cambia
  8. si `APROBADO`, acceso jugable queda habilitado
- Debe existir evidencia del camino feliz y al menos un camino de rechazo.
- No se permite bypass manual del estado funcional para declarar éxito.

### Fuentes documentales
- `10_Planeacion/tex/10_01_Roadmap_y_Fases.tex`
- `QuinielaBackend/src/modules/payments`
- `quinielahoras/apps/web/src/modules/payments`
- `quinielahoras/apps/web/src/modules/admin`

### No incluye
- feature freeze
- rehearsal operativa extendida

### Criterios de aceptacion
- Existe evidencia reproducible del flujo completo feliz.
- Existe evidencia reproducible de rechazo con motivo.
- El cambio de estado visible coincide con el backend real.

---

## QH-XX11 - Configurar Resend como SMTP en Supabase Auth

### Objetivo
Habilitar envío de correos transaccionales de autenticación con proveedor externo estable (`Resend`) en Supabase.

### Incluye
- `infra`: crear/verificar dominio remitente en Resend.
- `infra`: configurar credenciales SMTP de Resend en Supabase Auth.
- `testing`: validar envío real de correo de confirmación y reset.

### Criterios tecnicos
- Fuente funcional de verdad: configuración SMTP de Supabase Auth y cuenta Resend del proyecto.
- Proveedor SMTP final: `Resend`.
- El remitente debe usar dominio del proyecto (no correo personal).
- Flujos mínimos a validar:
  - confirmación de correo
  - recuperación de contraseña
- Si faltan credenciales SMTP válidas: no se declara Done.

### Fuentes documentales
- `QuinielaBackend/src/shared/config/env.ts`
- `quinielahoras/apps/web/src/modules/auth`
- `10_Planeacion/tex/10_01_Roadmap_y_Fases.tex`

### No incluye
- rediseño de templates de correo
- automatizaciones de marketing

### Criterios de aceptacion
- Supabase Auth envía correos usando Resend SMTP.
- Confirmación y reset llegan correctamente en pruebas reales.
- Configuración queda documentada en runbook interno.

---

## QH-XX12 - Comprar y configurar dominio operativo del proyecto

### Objetivo
Dejar dominio oficial comprado y operativo para uso en producto/comunicación.

### Incluye
- `operación`: compra del dominio final.
- `infra`: configuración DNS mínima requerida.
- `infra`: enlace del dominio con superficies necesarias del proyecto.

### Criterios tecnicos
- Fuente funcional de verdad: configuración de operación del proyecto y dominios usados en producto/comunicación.
- El dominio debe quedar bajo control del equipo (cuenta institucional o cuenta definida por proyecto).
- Debe existir registro documentado de:
  - proveedor
  - fecha de compra/expiración
  - responsable de renovación
- Debe validarse resolución DNS correcta al finalizar.

### Fuentes documentales
- `10_Planeacion/tex/10_01_Roadmap_y_Fases.tex`
- `01_Producto_y_Reglas`
- `09_UI_UX`

### No incluye
- rediseño de branding
- migración total de todos los entornos

### Criterios de aceptacion
- Dominio comprado y activo.
- DNS base configurado y validado.
- Evidencia de configuración guardada en documentación interna.

---

## Open Decisions / Unverified Items

- `Unverified`: estado real de merge de Supabase Auth en `main` backend/frontend según refs auditadas.
- `Closed by product for this planning`: Google Forms sale del sprint y no se proponen tickets sobre esa vía.

## Final Validation Checklist

- Baseline construida desde repos + docs + Jira: sí
- Carry-over separado de objetivo nuevo: sí
- Google Forms eliminado del backlog nuevo: sí
- Hardening separado de build: sí
- Dependencias contractuales explícitas: sí
- Scope exclusions explícitas: sí
- Open / Unverified listados sin inventar closure: sí
