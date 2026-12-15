# QH-187 - Auth/Onboarding - Decisiones Cerradas

Fecha: 2026-05-19  
Fuente: analisis de bug reproducido en produccion + validacion tecnica frontend/backend

## Contexto confirmado

- Supabase login puede responder `200`.
- Luego `GET /auth/me` responde `401` cuando el usuario aun no tiene perfil local en backend.
- Frontend intenta `POST /users` con payload incompleto.
- Backend responde `400` porque exige `displayName`, `username`, `phone`, `contactEmail`.

## Decisiones cerradas de implementacion

1. Crear ruta dedicada `\/auth\/complete-profile` para perfil incompleto.
2. No reutilizar `\/auth\/confirm` para evitar mezcla de responsabilidades.
3. Mantener backend sin cambios en este ticket; contrato de `POST /users` se respeta tal cual.
4. Mantener navegacion actual post-`/auth/me` `200` segun rol/estado ya implementado.
5. En frontend, enviar `POST /users` solo con payload completo:
   - `displayName`
   - `username`
   - `phone`
   - `contactEmail`
6. Implementar validaciones espejo en frontend:
   - `username`: `^[a-z0-9._]{3,20}$`
   - `phone`: `^\+[1-9]\d{7,14}$` (E.164)
   - `contactEmail`: email valido
   - `displayName`: requerido, maximo 100
7. Tratar `409` de `POST /users` como estado recuperable (continuar con `GET /auth/me`).
8. Implementar estados explicitos de UI en submit:
   - `idle`
   - `submitting`
   - `success`
   - `error`
9. Mostrar mensajes de error claros en espanol y ayudas inline de formato (especialmente telefono).
10. Cumplir baseline UX/accesibilidad:
   - labels explicitos
   - foco visible
   - errores asociados al campo
   - uso correcto en mobile y desktop

## Flujo final objetivo

1. Login Supabase exitoso.
2. Llamar `GET /auth/me`.
3. Si `401`, navegar a `\/auth\/complete-profile`.
4. Completar formulario y enviar `POST /users` con payload completo.
5. Si `201` o `409`, relanzar `GET /auth/me`.
6. Si `200`, continuar navegacion normal segun rol/estado.

## Criterios de aceptacion tecnicos

- No se envia `POST /users` con campos `undefined`.
- Usuario nuevo completa onboarding sin bucles ni bloqueo.
- El flujo funciona en desktop y mobile.
- Existe evidencia de red del camino feliz y de error de validacion controlado.

