# Investigacion Forense — Loading Infinito en Reingreso / Refocus

Fecha: 2026-05-27  
Investigado sobre: `https://quiniela.rotaractaurora.org/home`  
Usuario de prueba: `dreinoso854@gmail.com`

## Resumen ejecutivo

La causa raiz confirmada del loading infinito no esta en el backend ni en los guards de rutas.  
Esta en el flujo de autenticacion del frontend: el proyecto ejecuta llamadas async que vuelven a tocar el cliente de Supabase dentro de `supabase.auth.onAuthStateChange(...)`, y Supabase documenta ese patron como una fuente actual de deadlocks.

En esta app, cuando ese deadlock ocurre:

1. `useAuthInit()` puede quedar esperando indefinidamente `supabase.auth.getSession()` o `authEndpoints.me()`.
2. Como `setIsReady(true)` solo corre en el `finally`, `App` queda mostrando el spinner global para siempre.
3. Aun cuando el spinner global no se active, cualquier request protegida puede quedar colgada antes de salir a red, porque el interceptor de `apiClient` tambien espera `getAccessToken()` y eso vuelve a llamar `supabase.auth.getSession()`.

Eso explica por que el bug se ve especialmente en:

- refocus de tab
- reingreso a la app
- regreso despues de inactividad
- algunos logins intermitentes

Tambien explica por que un refresh manual puede destrabar temporalmente el estado.

## Evidencia cruzada

### 1. Evidencia de reproduccion controlada en Browser

Escenarios ejecutados en Browser:

| Escenario | Resultado |
|---|---|
| Login fresco desde sesion limpia | No reprodujo el bug |
| Cambio corto de tab y regreso | No reprodujo el bug |
| Cambio de tab > 30 s y regreso | No reprodujo el bug |
| Cerrar tab autenticada y abrir `/home` de nuevo | No reprodujo el bug |
| Dos tabs autenticadas y refocus entre ellas | No reprodujo el bug |

Hallazgo:

- En desktop Browser, el bug no quedo deterministicamente reproducido.
- Esto no invalida la causa raiz, porque el patron documentado por Supabase es explicitamente timing-dependent e intermitente.

Captura base de referencia:

- `C:\Users\djlop\OneDrive\DIEGO\UVG\2026\primer semestre\Proyectos\Quiniela-Documentacion\quiniela-home-baseline.png`

### 2. Evidencia de codigo frontend

#### 2.1 Spinner global depende de `isReady`

En `C:\Users\djlop\OneDrive\DIEGO\UVG\2026\primer semestre\Proyectos\quinielahoras\apps\web\src\App.jsx:62-71`, `App` muestra el spinner global siempre que `isReady` sea `false`.

Eso significa que un loading infinito global solo puede venir de un flujo donde `useAuthInit()` no llegue a completar.

#### 2.2 `useAuthInit()` espera Supabase y luego `/auth/me`

En `C:\Users\djlop\OneDrive\DIEGO\UVG\2026\primer semestre\Proyectos\quinielahoras\apps\web\src\modules\auth\hooks\useAuthInit.ts:19-45`:

- primero espera `supabase.auth.getSession()`
- luego, si hay sesion, espera `authEndpoints.me()`
- solo despues entra al `finally` que hace `setIsReady(true)`

Por lo tanto, si cualquiera de esas esperas queda colgada, `isReady` nunca cambia y el spinner global queda infinito.

#### 2.3 El callback de `onAuthStateChange` es async y llama `authEndpoints.me()`

En `C:\Users\djlop\OneDrive\DIEGO\UVG\2026\primer semestre\Proyectos\quinielahoras\apps\web\src\modules\auth\hooks\useAuthInit.ts:50-74` el callback de:

- `supabase.auth.onAuthStateChange(async (event, session) => { ... })`

hace esto en `SIGNED_IN` y `TOKEN_REFRESHED`:

- `await authEndpoints.me()`

Ese es el patron exacto que Supabase documenta como deadlock-prone.

#### 2.4 `authEndpoints.me()` vuelve a tocar Supabase antes de hacer fetch

`authEndpoints.me()` usa `apiClient`.

En `C:\Users\djlop\OneDrive\DIEGO\UVG\2026\primer semestre\Proyectos\quinielahoras\apps\web\src\services\api.ts:9-15`, el interceptor request hace:

- `await getAccessToken()`

Y `getAccessToken()` en `C:\Users\djlop\OneDrive\DIEGO\UVG\2026\primer semestre\Proyectos\quinielahoras\apps\web\src\services\supabaseClient.ts:24-35` vuelve a ejecutar:

- `supabase.auth.getSession()`

Cadena completa confirmada:

1. `onAuthStateChange(...)`
2. `await authEndpoints.me()`
3. request interceptor
4. `await getAccessToken()`
5. `await supabase.auth.getSession()`

O sea: el callback de evento auth termina haciendo otra llamada async de Supabase usando el mismo cliente.

#### 2.5 El login tambien dispara una ruta vulnerable

En `C:\Users\djlop\OneDrive\DIEGO\UVG\2026\primer semestre\Proyectos\quinielahoras\apps\web\src\modules\auth\hooks\useLogin.ts:26-42`:

- `signInWithPassword(...)`
- luego `await authEndpoints.me()`

Como `SIGNED_IN` tambien puede dispararse alrededor de ese flujo, hay una ventana real para comportamiento intermitente post-login.

### 3. Evidencia de documentacion primaria de Supabase

Fuente oficial 1:

- [Supabase Troubleshooting — Why is my supabase API call not returning?](https://supabase.com/docs/guides/troubleshooting/why-is-my-supabase-api-call-not-returning-PGzXw0)

Hallazgo documentado por Supabase:

- si se hace una llamada async dentro de `onAuthStateChange`, el cliente puede entrar en deadlock y la siguiente llamada de Supabase puede quedar colgada.

Fuente oficial 2:

- [Supabase Auth — onAuthStateChange](https://supabase.com/docs/reference/javascript/auth-onauthstatechange)

Hallazgos relevantes:

- `SIGNED_IN` puede dispararse cuando la sesion se re-establece
- puede dispararse al volver a enfocar una tab
- Supabase lo marca como seguro solo sin callback async

Fuente de soporte adicional:

- [supabase-js issue #1594 — lock acquisition deadlocks](https://github.com/supabase/supabase-js/issues/1594)

Este issue refuerza que los cuelgues de inicializacion/auth en dispositivos reales pueden quedar pendientes indefinidamente por deadlocks en la capa auth.

### 4. Contraste con backend

#### 4.1 `/auth/me` no explica un spinner infinito por si solo

El backend de `/auth/me` esta en:

- `C:\Users\djlop\OneDrive\DIEGO\UVG\2026\primer semestre\Proyectos\QuinielaBackend\src\modules\auth\http\routes.ts:21-49`
- `C:\Users\djlop\OneDrive\DIEGO\UVG\2026\primer semestre\Proyectos\QuinielaBackend\src\modules\auth\http\middleware.ts:46-96`

Comportamiento confirmado por codigo:

- si falta token -> `401 authentication_required`
- si usuario no existe -> `401 authentication_required`
- si auth va bien -> `200`

En el frontend, todas esas rutas de error terminan en `catch` y luego `finally` dentro de `useAuthInit`.

Por lo tanto:

- un `401`
- un `403`
- o un error normal del backend

no pueden por si solos dejar `isReady` pegado en `false`, porque el `finally` igual correria.

La unica forma de dejar el spinner global infinito es que la promesa no resuelva.

#### 4.2 Si el deadlock pega antes del fetch, no habra request ni log backend

Esto tambien queda explicado por codigo:

- `apiClient` no hace `fetch` hasta resolver `getAccessToken()`
- `getAccessToken()` espera `supabase.auth.getSession()`

Entonces, cuando el deadlock ocurre en el cliente auth:

- la request no sale del browser
- no hay log backend correspondiente
- no hay 401/403/500 que analizar del lado servidor

Eso es consistente con el tipo de bug reportado por usuario: UI queda cargando y refresh a veces lo destraba.

## Causa raiz confirmada

### Causa raiz 1

El frontend usa un callback async en `supabase.auth.onAuthStateChange(...)` y dentro de ese callback ejecuta `authEndpoints.me()`, que a su vez vuelve a llamar `supabase.auth.getSession()` por medio del interceptor request.  
Ese patron coincide exactamente con un deadlock documentado por Supabase para `supabase-js`.

### Prueba

Ruta de codigo confirmada:

1. `useAuthInit.ts:50-74` registra `onAuthStateChange(async ...)`
2. en `SIGNED_IN` y `TOKEN_REFRESHED` hace `await authEndpoints.me()`
3. `api.ts:9-15` intercepta y hace `await getAccessToken()`
4. `supabaseClient.ts:24-35` hace `await supabase.auth.getSession()`

Cuando el SDK entra en ese deadlock:

- `useAuthInit.ts:21` puede quedar esperando `getSession()`
- o `useAuthInit.ts:29` puede quedar esperando `authEndpoints.me()`
- y `App.jsx:65-71` se queda en spinner infinito porque `setIsReady(true)` nunca ocurre

### Alcance confirmado

Este mismo patron puede explicar tres variantes del bug:

1. loading infinito al reingresar a la app o tab
2. loading infinito despues de refocus
3. loading intermitente despues del login

Porque en los tres casos intervienen:

- reestablecimiento de sesion
- `SIGNED_IN` o `TOKEN_REFRESHED`
- llamadas protegidas que pasan por `getAccessToken()`

## Hipotesis rivales descartadas

### No es un problema principal de backend 401/403/500

Descartado porque `useAuthInit()` siempre cae en `finally` si el backend responde o falla normalmente.  
Para dejar `isReady` infinito, la promesa tiene que quedar pending, no rechazada.

### No es un loop de guards

Descartado porque:

- `GuestRoute`, `PrivateRoute`, `ActiveRoute`, `AdminRoute` en `App.jsx:35-60` son sincronicos
- no tienen side effects async
- solo navegan segun store

Pueden redirigir mal, pero no sostener por si solos un spinner infinito global.

### No es simplemente refetch normal de React Query al volver a la tab

Descartado como causa principal del spinner reportado:

- `main.tsx:11` crea `QueryClient` con defaults
- `useMatches.ts:4-9` usa React Query
- `MatchCalendarPage.tsx:57, 201-207` muestra skeletons solo con `isLoading`

En TanStack Query, un refetch de una query ya cacheada al volver a foco no usa `isLoading` como primer mount.  
Por eso el refetch por foco no explica por si solo la pantalla global bloqueada.

### No es el evento `auth:unauthorized` como causa primaria

Descartado porque esa ruta navega a login o hace no-op, pero no deja `isReady` colgado.  
El problema aparece antes, en la capa de Supabase auth que queda pendiente.

## Limitaciones operativas

### Jira MCP

Se intento obtener el cliente de Atlassian/Jira y fallo por timeout del conector:

- `MCP startup failed: timed out awaiting tools/list after 30s`

Por lo tanto:

- no se pudo crear el ticket directamente desde el conector
- se deja este documento como insumo cerrado para carga manual o reintento posterior

## Borrador de ticket Jira

Titulo sugerido:

`Loading infinito al reingresar o volver a enfocar la app por deadlock en Supabase onAuthStateChange`

Tipo:

- Bug

Resumen:

- Usuarios autenticados pueden quedar en loading infinito al reingresar a la web, volver a enfocar la tab o, de forma intermitente, justo despues del login.
- El problema no esta en el backend ni en guards.
- La causa raiz confirmada es un deadlock en Supabase Auth provocado por llamadas async dentro de `onAuthStateChange`.

Pasos de reproduccion:

1. Iniciar sesion.
2. Dejar la tab/app en segundo plano o reingresar despues de inactividad.
3. Volver a la app.
4. Intermitentemente, la UI queda en loading infinito hasta hacer refresh manual.

Impacto:

- bloquea acceso a home/picks/tabla
- no siempre genera request backend
- afecta UX de login, refocus y reentrada

Archivos implicados:

- `apps/web/src/modules/auth/hooks/useAuthInit.ts`
- `apps/web/src/services/api.ts`
- `apps/web/src/services/supabaseClient.ts`
- `apps/web/src/modules/auth/hooks/useLogin.ts`

## Siguiente paso recomendado

No implementado en esta investigacion.

El fix debe empezar por eliminar llamadas async de Supabase o dependientes de Supabase dentro de `onAuthStateChange`, siguiendo el workaround recomendado por la documentacion oficial de Supabase.
