# Predicciones Especiales V1: Campeon y Goleador

## Objetivo de este documento
Dejar cerradas, de forma explicita, las decisiones previas al planning tecnico de la primera version funcional de predicciones especiales.

Este documento existe para evitar improvisacion antes de abrir el plan de implementacion.

## Fecha
- 2026-06-10

## Alcance cerrado de producto
La V1 de predicciones especiales incluira unicamente:
- `Campeon`
- `Goleador`

Queda explicitamente fuera de esta V1:
- `Mejor jugador`
- `Mejor portero`
- cualquier otra prediccion especial adicional

## Estado real auditado

### Documentacion y reglas
Las reglas/documentacion auditadas hoy cierran `Campeon` y `Goleador` como predicciones especiales oficiales.

### Backend
El backend actual ya soporta en dominio y scoring:
- `CAMPEON`
- `GOLEADOR`

Hallazgos relevantes:
- el enum persistente actual de `SpecialPredictionType` solo contempla esos dos tipos
- el scoring ya asigna:
  - `CAMPEON = 20 puntos`
  - `GOLEADOR = 15 puntos`
- la logica actual de scoring especial ya existe; no se parte desde cero

### Frontend
El frontend actual esta desalineado con el backend en esta superficie:
- la UI placeholder menciona `Mejor jugador`, `Mejor portero` y `Campeon`
- no existe aun un flujo real conectado para capturar y persistir `Campeon` y `Goleador`

## Fuente de verdad de datos

### Campeon
La lista de paises/equipos saldra del catalogo interno de selecciones/equipos ya existente en el sistema.

No se creara una fuente paralela para equipos.

### Goleador
La lista de jugadores elegibles saldra del PDF oficial de FIFA:

- [Squad Lists - English (FIFA PDF)](https://fdp.fifa.org/assetspublic/ce281/pdf/SquadLists-English.pdf)

Decision cerrada:
- no se usara free text para guardar goleador
- no se consultara el PDF desde frontend
- no se parseara el PDF en runtime de la app

La app trabajara sobre un catalogo interno propio generado a partir de ese PDF.

## Estrategia cerrada para jugadores

### Importacion
Se implementara un script de importacion porque el formato del PDF es suficientemente consistente para intentarlo de forma automatizada.

El script debera:
- leer el PDF oficial
- extraer el roster del torneo
- normalizar jugadores
- asociar cada jugador a su seleccion
- poblar un catalogo persistido por backend

### Persistencia
Decision cerrada:
- el catalogo de jugadores vivira en una tabla propia de base de datos

No se cerrara esta V1 con un JSON local como fuente primaria final.

### Actualizacion del catalogo
Decision cerrada:
- V1 usa catalogo congelado
- no habra sincronizacion automatica posterior contra FIFA
- cualquier actualizacion futura del catalogo queda fuera de esta entrega

## Modelo funcional cerrado

### Lo que se guardara en predicciones especiales
Decision cerrada:
- `Campeon` se guarda contra equipo/pais del catalogo interno
- `Goleador` se guarda contra `playerId` interno

No se guardara el nombre libre del jugador como identidad primaria de la prediccion.

## Campos minimos del catalogo de jugadores
Decision cerrada:
- `id`
- `name`
- `shirtName`
- `teamCode`
- `teamName`
- `position`

Notas:
- `shirtName` se conserva porque puede ser util para display y normalizacion futura
- `position` se conserva para enriquecer busqueda/visualizacion, aunque en V1 el filtro de goleador incluira a todos los jugadores

## Regla cerrada de elegibilidad del catalogo
Decision cerrada:
- el catalogo de `Goleador` incluira a todos los jugadores del PDF

No se filtrara solo por delanteros o mediocampistas en esta primera version.

## Regla cerrada de busqueda en frontend
La seleccion de `Goleador` se hara mediante buscador/autocomplete mostrando:
- nombre del jugador
- seleccion/equipo
- posicion

## Reglas cerradas de scoring
Se ratifican como oficiales para V1:
- `Campeon = 20 puntos`
- `Goleador = 15 puntos`

## Regla cerrada de lock
Las predicciones especiales de V1 se podran editar hasta:
- `5 minutos antes de que empiece el primer partido del Mundial`

Esta misma regla aplica a:
- `Campeon`
- `Goleador`

## Verificacion de datos actuales en produccion

### Hallazgo cerrado
Se verifico en Supabase que actualmente no existen registros en `SpecialPrediction`.

Resultado observado:
- `No rows returned` al agrupar por `type` en `SpecialPrediction`

### Implicacion
- no hay backfill que rescatar
- no hay migracion de datos productivos de predicciones especiales que preservar
- el planning tecnico solo debe contemplar cuidado de esquema/contrato, no conversion de datos existentes

## Implicaciones por capa

### Backend
La implementacion backend debera cubrir al menos:
- tabla/catalogo de jugadores del torneo
- script de importacion desde PDF FIFA
- endpoints para exponer opciones de `Campeon` y `Goleador`
- endpoints o flujo real para crear, leer y actualizar predicciones especiales
- validaciones de tipo, identidad y lock temporal
- compatibilidad con scoring existente de `CAMPEON` y `GOLEADOR`
- pruebas automatizadas del import, contrato y reglas de bloqueo

### Frontend
La implementacion frontend debera cubrir al menos:
- eliminar placeholder actual de `Mejor jugador` y `Mejor portero`
- reemplazarlo por flujo real de `Campeon` y `Goleador`
- selector de pais para `Campeon`
- autocomplete para `Goleador`
- lectura de datos existentes
- guardado y edicion
- estados de carga, error y lock
- copy consistente con reglas oficiales

### Integracion
La entrega debera validarse extremo a extremo:
- catalogo de equipos visible
- catalogo de jugadores importado y consultable
- seleccion de `Campeon`
- seleccion de `Goleador`
- persistencia correcta
- respeto del lock
- scoring coherente con tipos soportados

## Riesgos ya identificados antes del planning

### Riesgo 1: calidad del parseo del PDF
Aunque el formato se percibe consistente, el planning debe contemplar validacion del parseo contra una muestra real del PDF completo.

### Riesgo 2: identidad de jugador
La V1 debe cerrar desde el inicio el uso de `playerId` interno para evitar ambiguedad por nombres repetidos o variantes ortograficas.

### Riesgo 3: drift entre frontend y backend
El frontend hoy no refleja el alcance real soportado por backend. El planning debe tratar esto como correccion de contrato ademas de nueva funcionalidad visible.

## Decisiones cerradas
- V1 incluye solo `Campeon` y `Goleador`
- `Mejor jugador` y `Mejor portero` quedan fuera
- paises salen del catalogo actual de equipos
- jugadores salen del PDF oficial de FIFA
- se implementara script de importacion
- el catalogo de jugadores vivira en tabla propia
- `Goleador` se guardara por `playerId`
- el catalogo incluira a todos los jugadores del PDF
- frontend usara autocomplete con `name + team + position`
- el catalogo quedara congelado en V1
- scoring oficial ratificado:
  - `Campeon = 20`
  - `Goleador = 15`
- lock oficial ratificado:
  - hasta 5 minutos antes del primer partido del Mundial
- no existen predicciones especiales productivas a preservar hoy

## Lo unico que debe validarse dentro de Fase 0 del futuro planning
Aunque ya no quedan decisiones abiertas de producto para V1, el plan tecnico debe arrancar verificando:
- contrato/backend real actual para `SpecialPrediction`
- si el modelo actual requiere extenderse para usar `playerId` en vez de nombre
- que no existan datos ocultos o inconsistentes fuera de la consulta productiva ya ejecutada
- viabilidad real del parseo sobre el PDF FIFA completo

## Conclusion
Con las decisiones anteriores, el proyecto queda listo para un planning tecnico formal separado en:
- backend
- frontend
- integracion y QA end-to-end

La implementacion ya no depende de cerrar dudas de producto; depende de ejecutar el diseno tecnico sobre un alcance V1 explicitamente acotado.
