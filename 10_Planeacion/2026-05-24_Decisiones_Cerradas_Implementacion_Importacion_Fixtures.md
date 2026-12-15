# Decisiones cerradas de implementacion: importacion de fixtures + sync de resultados

## Objetivo

Cerrar las decisiones tecnicas previas a implementacion para soportar:

1. importacion de fixtures desde `football-data.org`;
2. materializacion local de `Team` y `Match`;
3. convivencia correcta con el sync de resultados ya existente.

Estas decisiones siguen:

- `SOLID`
- `KISS`
- `YAGNI`
- `DRY`
- `SRP`
- idempotencia first
- source of truth explicita
- fail-safe defaults
- configuracion explicita sobre heuristicas
- auditoria y trazabilidad

## Matriz de decisiones cerradas

| Decision | Cierre |
|---|---|
| `Match.homeTeamId` / `awayTeamId` | Pasan a `nullable` para soportar KO futuros sin equipos definidos. |
| Placeholder de KO | Agregar `homeSlotLabel` y `awaySlotLabel` en `Match`. Se usan para mostrar `Ganador Grupo A`, `Segundo Grupo B`, `Por definir`, etc. |
| Identidad canonica del fixture | Se mantiene `Match.externalProvider + Match.externalMatchId`. Nunca crear un segundo match para el mismo fixture externo. |
| Politica de importacion | Importar el torneo completo (`WC`) con upsert idempotente. No esperar a que existan todos los equipos definidos. |
| Politica de update | El import puede actualizar: `kickoffAt`, `status`, `matchday`, `phaseId`, `groupLabel`, `homeTeamId`, `awayTeamId`, `homeSlotLabel`, `awaySlotLabel`. No cambia `id` local ni crea duplicados. |
| Mapping `competition -> Tournament` | Configuracion explicita y cerrada. Para este slice: `FOOTBALL_DATA_ORG + WC -> tournamentId del Mundial 2026 local`. No heuristicas por nombre. |
| Mapping `stage -> Phase` | Tabla explicita: `GROUP_STAGE -> Grupos`, `LAST_32 -> Dieciseisavos`, `LAST_16 -> Octavos de final`, `QUARTER_FINALS -> Cuartos de final`, `SEMI_FINALS -> Semifinales`, `THIRD_PLACE -> Tercer lugar`, `FINAL -> Final`. |
| Manejo de `group` | Agregar `groupLabel` en `Match`, nullable. Guardar el valor externo (`GROUP_A`, etc.). No mezclarlo con `Phase`. |
| Equipos nulos en KO | Se importa el fixture igual. Si `homeTeam`/`awayTeam` vienen `null`, se persisten `homeTeamId = null`, `awayTeamId = null`, y se llenan los slot labels. |
| Identidad de equipos | Se mantiene `Team.externalProvider + Team.externalTeamId` como identidad externa primaria. `tla`, `code` y `fifaCode` no son la clave primaria del provider. |
| Uso de `tla` | Se puede mapear a `fifaCode` solo como metadata visible, no como identificador confiable. |
| Endpoint admin | Crear `POST /admin/matches/import-fixtures`. Accion separada de `POST /admin/results/sync-pending`. |
| Payload del endpoint | Minimalista y explicito: `{ tournamentCode: "WC" }` en este primer slice. Sin filtros extra hasta necesitarlos. |
| Respuesta del endpoint | Debe devolver resumen operativo: `runId`, `evaluated`, `created`, `updated`, `skipped`, `failed`, `items[]`. |
| Auditoria operativa | Crear corrida/eventos de importacion separados de resultados. Una corrida por ejecucion y un evento por fixture procesado. |
| Convivencia con sync de resultados | `sync resultados` no crea fixtures. Solo opera sobre matches ya importados y mapeados. |
| Orden del flujo admin | 1. Importar/actualizar partidos. 2. Sincronizar resultados. Dos acciones separadas tambien en UI. |
| Estrategia de ejecucion inicial | Manual admin primero. Cron despues. |
| Regla de fail-safe | Si un fixture externo viene incompleto pero estructuralmente valido, se guarda. Si viene invalido, se salta con reason code y auditoria. |
| Regla de idempotencia | Reimportar no duplica `Team` ni `Match`; solo actualiza campos permitidos. |
| Alcance del primer slice | Solo `football-data.org` y solo el torneo configurado. Sin multi-provider ni import generico todavia. |

## Implicaciones directas

### Modelo

- `Match` deja de asumir equipos siempre definidos.
- `Match` necesita soportar:
  - `homeTeamId?`
  - `awayTeamId?`
  - `homeSlotLabel?`
  - `awaySlotLabel?`
  - `groupLabel?`

### Flujo admin

- `Importar/actualizar partidos` y `Sincronizar resultados` quedan separados.
- El primer flujo crea o actualiza calendario local.
- El segundo flujo solo actualiza resultados oficiales sobre calendario ya existente.

### Implementacion

- El primer slice no necesita cron.
- El primer slice no necesita multi-provider.
- El primer slice si necesita:
  - provider de fixtures;
  - servicio de importacion;
  - upsert de `Team`;
  - upsert de `Match`;
  - auditoria operativa.

## Estado

Con esta matriz, las decisiones previas a implementacion quedan cerradas a nivel funcional y tecnico de alto nivel.
