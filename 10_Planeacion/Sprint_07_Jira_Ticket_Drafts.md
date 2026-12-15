# Sprint 7 Jira Ticket Drafts (No Assumptions)

## 1) Reality Snapshot

Fecha: 2026-05-14  
Baselines verificados:
- `QuinielaBackend/main` -> `92f79e3`
- `quinielahoras/main` -> `0a1009e`
- `Quiniela-Documentacion/main` -> `0fcdf8b`

Evidencia principal:
- Roadmap Sprint 7 prioriza hardening y refactor de comprobantes via Google Forms (`10_Planeacion/tex/10_01_Roadmap_y_Fases.tex`).
- Backend main expone flujo actual de comprobantes por API propia:
  - `POST /payments/proofs`
  - `PATCH /payments/proofs/{paymentProofId}/review`
  (`QuinielaBackend/src/modules/payments/http/routes.ts`, `docs/api/openapi.yaml`).
- Frontend main mantiene flujo actual con carga interna de comprobante:
  - pantalla y copy de upload
  - CTA de “Sube tu comprobante”
  (`quinielahoras/apps/web/src/modules/payments/pages/ActivationStatusPage.tsx`).
- Frontend main refleja contrato auth legacy (`/auth/login`, `/auth/refresh`) en `services/endpoints/auth.ts`.

Input obligatorio del usuario para este planning:
- Supabase Auth debe considerarse **ya terminado y mergeado** para planificación Sprint 7, aunque el snapshot de `main` no lo refleje aun.
- Por lo tanto, Sprint 7 no se planifica como “migracion auth”, sino como **hardening** y cierre operativo.

Gap de fuente:
- Estado real Jira de Sprint 7: `Unverified` (no consultado en esta sesion).

## 2) Backend Capability Audit

| Capability | Estado |
|---|---|
| Flujo administrativo de comprobantes (`payments/proofs`, review) | functionally present |
| Ingest de evidencia desde formulario externo (Google Forms) | not present |
| Contrato canonico de correlacion referencia->usuario para evidencia externa | partial |
| Trazabilidad de activacion por evidencia externa end-to-end | partial |
| Auth Supabase (considerado por input de planning) | present but risky |

## 3) Frontend Capability Audit

| Capability | Estado |
|---|---|
| Pantalla de activacion y estado visible del usuario | functionally present |
| Flujo UX de comprobante via formulario externo (sin upload interno) | not present |
| Mensajeria de estado alineada a “formulario enviado != cuenta activa” | partial |
| Compatibilidad auth Supabase (considerado por input de planning) | present but risky |

## 4) Absorption Matrix

| capability | roadmap sprint owner | backend status | frontend status | jira status | documentation status | absorbed early (yes/no) | needs hardening (yes/no) | recommended action |
|---|---|---|---|---|---|---|---|---|
| Flujo de comprobantes via Google Forms | Sprint 7 | not present | not present | Unverified | target definido en roadmap | no | yes | build backend + build frontend + contrato |
| Correlacion canonica de evidencia externa con usuario | Sprint 7 | partial | n/a | Unverified | parcial (sin contrato tecnico exacto) | no | yes | ticket backend de contrato e ingest |
| Revision admin y cambio de estado funcional sobre evidencia externa | Sprint 7 | partial | partial | Unverified | funcionalmente definido | no | yes | ticket backend de reconciliacion + tests |
| UX de activacion centrada en plataforma con formulario externo | Sprint 7 | n/a | partial | Unverified | definido por flujo frontend/docs | no | yes | ticket frontend de refactor de pantalla |
| Auth Supabase cross-repo | Track transversal | present but risky | present but risky | Unverified | reconocido en roadmap | yes | yes | ticket de hardening cross-repo |

## 5) Boundary Statement

Incluye Sprint 7:
- refactor operativo de comprobantes a Google Forms;
- cierre de contrato backend de ingest/correlacion de evidencia externa;
- refactor frontend de activacion para eliminar upload interno;
- hardening de compatibilidad auth Supabase y validacion cross-repo.

Excluye Sprint 7:
- nuevas features de scoring/leaderboard;
- rediseño de reglas de activacion de negocio;
- cambios de producto fuera de activacion/hardening.

## 6) Backlog Candidate (por bucket)

1. Backend build
- QH-XX01
- QH-XX02
- QH-XX03

2. Backend hardening
- QH-XX06

3. Frontend build
- QH-XX04

4. Frontend hardening
- QH-XX05

5. Cross-repo contract validation
- QH-XX07

## 7) Dependency Map

- QH-XX01 blocks QH-XX02, QH-XX04
- QH-XX02 blocks QH-XX03
- QH-XX04 blocks QH-XX05
- QH-XX03 and QH-XX05 block QH-XX07
- QH-XX06 can run in parallel

## 8) Ticket Drafts

---

### QH-XX01 - Definir contrato backend canonico para ingest de evidencia desde Google Forms

**Type**: Task  
**Labels**: `backend`, `payments`, `integrations`, `google-forms`, `sprint-7`  
**Dependencies**: None

#### Objetivo
Definir un contrato backend canonico y validable para convertir respuestas de Google Forms en evidencia de comprobante correlacionable con un usuario.

#### Incluye
- `backend`: contrato de input normalizado de evidencia externa.
- `backend`: validaciones obligatorias de referencia canonica y datos minimos de correlacion.
- `backend`: mapeo de errores publicos para payload invalido/no correlacionable.
- `testing`: pruebas unitarias de validacion de payload y correlacion.

#### Criterios tecnicos
- Fuente de verdad: flujo de activacion por comprobante y responsabilidad de `payments`.
- El contrato minimo debe exigir: `referenceCode`, `registeredEmail`, `depositDate`, `amount`, `paymentIdentifier`, `evidenceLocator`.
- Respuesta externa sin `referenceCode` o sin correlacion determinista con usuario debe rechazarse.
- No se permite activar usuario en esta etapa.

#### Fuentes documentales
- `03_Backend/tex/03_02_Procesos_de_Negocio.tex`
- `03_Backend/tex/03_01_Modulos_y_Responsabilidades.tex`
- `05_Datos/tex/05_02_Entidades_y_Relaciones.tex`
- `10_Planeacion/tex/10_01_Roadmap_y_Fases.tex`

#### No incluye
- Aprobacion/rechazo administrativo.
- UI de activacion.
- Notificaciones.

#### Criterios de aceptacion
- Existe contrato tecnico backend unico para ingest de evidencia externa.
- Payload sin campos minimos obligatorios responde error publico de validacion.
- Correlacion fallida referencia/usuario responde error publico no ambiguo.
- Pruebas cubren caso valido y al menos dos casos invalidos.

---

### QH-XX02 - Implementar ingest backend de respuestas Google Forms hacia PaymentProof revisable

**Type**: Task  
**Labels**: `backend`, `payments`, `google-forms`, `data`, `sprint-7`  
**Dependencies**: Blocked by `QH-XX01`

#### Objetivo
Persistir cada evidencia valida proveniente de Google Forms como `PaymentProof` revisable por administracion.

#### Incluye
- `backend`: transformacion de payload normalizado a `PaymentProof`.
- `backend`: persistencia de evidencia y metadata minima para revision.
- `audit`: trazabilidad minima de evento de ingest.
- `testing`: pruebas de creacion e idempotencia operacional.

#### Criterios tecnicos
- Fuente de verdad: modulo `payments` como dueno de evidencia.
- La ingest no cambia estado funcional del usuario por si sola.
- Debe prevenir duplicados funcionales por misma referencia y mismo usuario dentro de ventana operativa definida por el modulo.
- Debe registrar evento auditable de ingest con actor/sistema y referencia.

#### Fuentes documentales
- `03_Backend/tex/03_01_Modulos_y_Responsabilidades.tex`
- `03_Backend/tex/03_04_Endpoints_Conceptuales.tex`
- `05_Datos/tex/05_04_Auditoria_y_Trazabilidad.tex`

#### No incluye
- Resolucion administrativa.
- Autoaprobacion.
- Frontend.

#### Criterios de aceptacion
- Evidencia valida crea `PaymentProof` revisable.
- Reintento del mismo payload no produce duplicacion divergente.
- El estado funcional del usuario no cambia en ingest.
- Se registra evento de auditoria minimo de ingest.

---

### QH-XX03 - Reconciliar revision administrativa de evidencia externa con estado funcional de usuario

**Type**: Task  
**Labels**: `backend`, `payments`, `users`, `admin`, `sprint-7`  
**Dependencies**: Blocked by `QH-XX02`

#### Objetivo
Cerrar el flujo administrativo para que evidencia ingresada por formulario externo pueda aprobarse o rechazarse con cambio de estado funcional trazable.

#### Incluye
- `backend`: uso de flujo de review admin sobre evidencias ingeridas.
- `backend`: transicion de estado funcional segun resolucion administrativa.
- `audit`: evento de resolucion con actor, evidencia y resultado.
- `testing`: pruebas de aprobar, rechazar y no-op por doble resolucion.

#### Criterios tecnicos
- Fuente de verdad: estado funcional en `users`; revision de evidencia en `payments`.
- Solo la resolucion admin puede cambiar estado funcional.
- Resolucion repetida de evidencia ya resuelta debe devolver conflicto/estado invalido consistente.
- Debe mantenerse consistencia entre `PaymentProof.status` y `User.functionalStatus`.

#### Fuentes documentales
- `01_Producto_y_Reglas/tex/01_02_Estados_y_Flujos.tex`
- `03_Backend/tex/03_04_Endpoints_Conceptuales.tex`
- `05_Datos/tex/05_01_Modelo_de_Dominio.tex`
- `05_Datos/tex/05_04_Auditoria_y_Trazabilidad.tex`

#### No incluye
- Reglas antifraude avanzadas.
- Notificaciones externas.
- Rediseño de estados funcionales.

#### Criterios de aceptacion
- Aprobacion mueve usuario a estado activo segun regla vigente.
- Rechazo mantiene usuario no activo segun regla vigente.
- Doble resolucion de misma evidencia no muta estado por segunda vez.
- Auditoria registra cada resolucion administrativa.

---

### QH-XX04 - Refactor frontend de activacion para flujo externo Google Forms sin upload interno

**Type**: Task  
**Labels**: `frontend`, `activation`, `payments`, `google-forms`, `sprint-7`  
**Dependencies**: Blocked by `QH-XX01`

#### Objetivo
Actualizar la experiencia de activacion para que el usuario use Google Forms como canal de evidencia y la plataforma quede como superficie principal de estado.

#### Incluye
- `frontend`: eliminar paso de carga interna de archivo en flujo de activacion.
- `frontend`: mostrar referencia canonica, instrucciones de deposito y CTA a formulario oficial.
- `frontend`: estados visibles de cuenta y siguiente accion sin inventar estados funcionales.
- `testing`: pruebas de rendering por estado y comportamiento de CTA.

#### Criterios tecnicos
- Fuente de verdad: flujo de activacion documentado para formulario externo.
- Debe quedar explicito en UI que enviar formulario no activa automaticamente la cuenta.
- Debe conservarse el gating por estado funcional (`PENDIENTE/ACTIVO/RECHAZADO/BLOQUEADO`).
- No deben quedar componentes de upload interno activos en ruta de activacion.

#### Fuentes documentales
- `04_Frontend/tex/04_02_Flujos_y_Paginas.tex`
- `04_Frontend/tex/04_03_Estado_Validacion_y_Datos.tex`
- `01_Producto_y_Reglas/tex/01_02_Estados_y_Flujos.tex`
- `10_Planeacion/tex/10_01_Roadmap_y_Fases.tex`

#### No incluye
- Cambios a scoring, picks o leaderboard.
- Implementacion backend de ingest.
- Campañas de marketing.

#### Criterios de aceptacion
- Ruta de activacion ya no solicita upload interno de comprobante.
- El usuario ve referencia canonica e instrucciones con enlace al formulario oficial.
- La UI no comunica activacion inmediata tras enviar formulario.
- Pruebas cubren al menos estado pendiente, rechazado y activo.

---

### QH-XX05 - Hardening frontend de estado remoto de activacion post-envio de formulario

**Type**: Task  
**Labels**: `frontend`, `hardening`, `activation`, `state`, `sprint-7`  
**Dependencies**: Blocked by `QH-XX04`

#### Objetivo
Asegurar que la plataforma refleje consistentemente el estado de activacion luego del envio de evidencia externa sin estados visuales ambiguos.

#### Incluye
- `frontend`: invalidacion/refetch de estado de activacion tras acciones del flujo.
- `frontend`: mensajeria funcional consistente con respuesta backend.
- `testing`: pruebas de transiciones visibles y manejo de error recuperable.

#### Criterios tecnicos
- Fuente de verdad: estado remoto de usuario y resolucion administrativa backend.
- Si no hay senal backend de “evidencia recibida” como estado separado, frontend no debe inventar estado funcional nuevo.
- Debe existir fallback visual claro para errores de sincronizacion.
- La logica de sincronizacion debe quedar en hooks/servicios, no dispersa en componentes.

#### Fuentes documentales
- `04_Frontend/tex/04_03_Estado_Validacion_y_Datos.tex`
- `04_Frontend/tex/04_02_Flujos_y_Paginas.tex`
- `01_Producto_y_Reglas/tex/01_02_Estados_y_Flujos.tex`

#### No incluye
- Nuevos endpoints backend.
- Nuevo estado funcional de dominio.
- Rediseño visual completo del modulo.

#### Criterios de aceptacion
- Tras enviar evidencia externa, la vista reconcilia estado remoto sin recarga manual obligatoria.
- Errores de consulta muestran feedback funcional recuperable.
- No se muestran estados funcionales no definidos por dominio.
- Pruebas cubren al menos una transicion positiva y una de error.

---

### QH-XX06 - Hardening backend de seguridad operativa en auth y payments para salida v1

**Type**: Task  
**Labels**: `backend`, `security`, `hardening`, `auth`, `payments`, `sprint-7`  
**Dependencies**: None

#### Objetivo
Reducir riesgo operativo de salida en auth y activacion aplicando controles minimos verificables de seguridad y manejo de errores.

#### Incluye
- `backend`: normalizar errores publicos en endpoints sensibles.
- `backend`: asegurar que logs no expongan tokens ni datos sensibles de comprobantes.
- `testing`: pruebas negativas de autorizacion y validacion de entrada en auth/payments.

#### Criterios tecnicos
- Fuente de verdad: politicas de errores y seguridad del backend.
- Debe mantenerse taxonomia publica estable de errores sin fuga de detalle interno.
- Debe verificarse redaccion de logs en eventos de auth/payments.
- Cobertura minima: token invalido, permiso insuficiente y payload invalido.

#### Fuentes documentales
- `07_Seguridad_y_Operacion`
- `03_Backend/tex/03_04_Endpoints_Conceptuales.tex`
- `05_Datos/tex/05_04_Auditoria_y_Trazabilidad.tex`

#### No incluye
- Pentest completo.
- Cambios de arquitectura de autenticacion.
- Nuevas reglas de negocio.

#### Criterios de aceptacion
- Endpoints sensibles responden errores publicos consistentes.
- Logs auditados no incluyen secretos/tokens ni evidencia sensible completa.
- Pruebas negativas minimas pasan en auth/payments.
- Queda checklist de controles aplicados para release.

---

### QH-XX07 - Validacion cross-repo final de flujo activacion + auth para release candidate

**Type**: Task  
**Labels**: `backend`, `frontend`, `integration`, `hardening`, `sprint-7`  
**Dependencies**: Blocked by `QH-XX03`, `QH-XX05`

#### Objetivo
Validar de extremo a extremo que registro/autenticacion/activacion por formulario externo operen sin drift entre frontend y backend.

#### Incluye
- `backend`: ejecucion de casos e2e de activacion y auth.
- `frontend`: verificacion de consumo real de contratos finales.
- `testing`: evidencia reproducible de escenarios minimos de salida.

#### Criterios tecnicos
- Fuente de verdad: contratos runtime finales de backend + flujos frontend activos.
- Debe validarse al menos: usuario pendiente, evidencia enviada, resolucion admin, usuario activo.
- Debe validarse auth operativa post-hardening segun supuesto de Supabase absorbido.
- Cualquier gap contractual detectado debe quedar explicitado y clasificado como blocker/no-blocker.

#### Fuentes documentales
- `10_Planeacion/tex/10_01_Roadmap_y_Fases.tex`
- `03_Backend/tex/03_02_Procesos_de_Negocio.tex`
- `04_Frontend/tex/04_02_Flujos_y_Paginas.tex`
- `12_Decisiones_por_Sprint/tex/12_06_Sprint_06_contenido.tex`

#### No incluye
- Nuevas features.
- Cambios UX mayores fuera de activacion.
- Optimizaciones no bloqueantes post-release.

#### Criterios de aceptacion
- Existe evidencia e2e reproducible del flujo completo de activacion.
- Frontend y backend consumen/exponen el mismo contrato final sin adapters ad-hoc.
- El flujo termina con usuario activo solo tras resolucion administrativa.
- Los gaps remanentes quedan listados con severidad y accion siguiente.

## 9) Jira Creation Log

No ejecutado en esta sesion (solicitado: no tocar Jira todavia).

## 10) Final Validation Checklist (Planning)

- Baseline tomado de `main/main/main`: Yes
- Separacion de hardening vs build: Yes
- Scope Sprint 7 alineado a roadmap: Yes
- Dependencias solo por bloqueo tecnico real: Yes
- Tickets con secciones obligatorias completas: Yes
- 3-5 criterios de aceptacion por ticket: Yes
- Open gaps marcados como `Unverified`: Yes

## Trazabilidad Capacidad -> Ticket -> Evidencia

| Capacidad | Ticket(s) | Evidencia |
|---|---|---|
| Flujo comprobantes via Forms | QH-XX01, QH-XX02, QH-XX04 | `10_01_Roadmap_y_Fases.tex` (Sprint 7 + Google Forms), `03_02_Procesos_de_Negocio.tex` |
| Correlacion evidencia externa->usuario | QH-XX01 | `03_01_Modulos_y_Responsabilidades.tex`, `05_02_Entidades_y_Relaciones.tex` |
| Resolucion admin + estado funcional | QH-XX03 | `src/modules/payments/http/routes.ts`, `01_02_Estados_y_Flujos.tex` |
| UI activacion sin upload interno | QH-XX04, QH-XX05 | `apps/web/src/modules/payments/pages/ActivationStatusPage.tsx`, `04_02_Flujos_y_Paginas.tex` |
| Hardening auth/payments para salida | QH-XX06, QH-XX07 | `10_01_Roadmap_y_Fases.tex` (objetivo Sprint 7), `07_Seguridad_y_Operacion` |
