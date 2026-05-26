# Pendientes UI/UX Frontend (2026-05-23)

## Objetivo de este documento
Registrar mejoras de UI/UX pendientes para priorizacion y ejecucion en siguientes iteraciones.

## 1) Inicio (Home)
- Evaluar mover la tabla de posiciones al inicio para que sea lo primero que ve el usuario al entrar.
- Analizar si "Inicio" debe convertirse en una vista centrada en ranking/posicion personal.
- Definir impacto en navegacion si la tabla se mueve desde su pagina actual.

## 2) Predicciones (generales)
- Mantener prioridad alta para mejoras de la experiencia en Predicciones.
- Revisar estructura visual para que el estado de cada pick sea mas claro.

## 3) Predicciones especiales
- Definir como se cargaran y administraran catalogos para:
- Mejor jugador.
- Mejor portero.
- Campeon mundial (paises).
- Acordar si estas listas vienen de backend, archivo versionado o integracion externa.
- Definir reglas de actualizacion (manual vs automatica) y validaciones.

## 4) Filtros en Mis Predicciones
- Agregar filtros por fase de torneo/grupo.
- Estado actual de filtros: `todos`, `pendientes`, `guardados`, `cerrados`, `proximos`.
- Nuevo requerimiento: filtro adicional por fase (ej. grupos/eliminatorias u otras fases definidas en backend).

## 5) Tabla / Leaderboard
- Unificar terminologia en toda la app: evitar mezcla entre "Tabla" y "Leaderboard".
- Mejorar UI del leaderboard (actualmente percibida como basica).
- Evaluar eliminar tabs "por fases" y "por jornada" si no aportan valor real.
- Si se elimina segmentacion, consolidar una pagina unica de posiciones.
- Evaluar mover esa pagina consolidada a Inicio.

## 6) Reglas oficiales
- Corregir integracion visual de la pagina de reglas.
- Problema reportado: no mantiene layout consistente (header/footer/sidebar).
- Definir solucion:
- Opcion A: envolver Reglas dentro del layout principal.
- Opcion B: mantener vista aislada pero con header/footer consistentes de marca.

## 7) Decisiones pendientes de producto/diseno
- Confirmar arquitectura final de navegacion entre Inicio, Predicciones y Tabla.
- Confirmar nombre oficial de la seccion de ranking ("Tabla" o "Leaderboard").
- Confirmar si predicciones especiales seran obligatorias u opcionales para todos los usuarios.

## 8) Propuesta de priorizacion inicial
1. Unificacion de textos ("Tabla" vs "Leaderboard") y consistencia visual de Reglas.
2. Definicion UX de Inicio + consolidacion de Tabla.
3. Filtros por fase en Mis Predicciones.
4. Modelo de datos y UX de Predicciones especiales.
5. Refinamiento visual final de Predicciones y Leaderboard.

## 9) Nota de seguimiento
- Este documento captura pendientes; no implica decision final de implementacion.
- Cuando se apruebe cada punto, crear tickets tecnicos separados (frontend/backend) con criterios de aceptacion.

## 10) Flujo de comprobante rechazado
- Mostrar al participante el motivo real de rechazo del comprobante cuando administracion rechaza la solicitud.
- Validar y corregir el flujo de reenvio tras rechazo: hoy el upload puede indicar que el archivo se subio correctamente, pero falla el registro posterior del comprobante.
- Revisar la regla de backend/frontend para permitir reintento legitimo cuando el comprobante anterior ya fue rechazado.
- Corregir la accion `Guardar y salir`: actualmente no cierra sesion; debe cerrar sesion y sacar al usuario del flujo autenticado.
- Tratar este punto como incidencia transversal `frontend + backend`, no solo ajuste visual.
