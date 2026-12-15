# Research Provider: football-data.org v4 para importacion de fixtures y sync de resultados

## Objetivo

Cerrar, con evidencia y sin asumir, que ofrece realmente `football-data.org v4` para soportar:

1. importacion de fixtures/partidos al modelo local;
2. sincronizacion posterior de resultados oficiales.

Este documento cubre solo evidencia del provider y evidencia documental ya existente del proyecto. No define implementacion de codigo.

## Fuentes usadas

### Documentacion oficial

- [Overview](https://docs.football-data.org/general/v4/index.html)
- [Resources](https://docs.football-data.org/general/v4/resources.html)
- [Competition](https://docs.football-data.org/general/v4/competition.html)
- [Match](https://docs.football-data.org/general/v4/match.html)
- [API policies](https://docs.football-data.org/general/v4/policies.html)
- [Lookup Tables](https://docs.football-data.org/general/v4/lookup_tables.html)
- [Dealing with scores](https://docs.football-data.org/general/v4/overtime.html)
- [Errors](https://docs.football-data.org/general/v4/errors.html)

### Evidencia documental interna previa

- `06_Integraciones/tex/06_01_API_de_Resultados.tex`
- `06_Integraciones/tex/06_02_Sincronizacion_y_Fallback_Manual.tex`
- `12_Decisiones_por_Sprint/tex/12_05_Sprint_05_contenido.tex`

### Evidencia real del token actual

- `GET /competitions`
- `GET /competitions/WC`
- `GET /competitions/WC/matches`

## Hallazgos oficiales del provider

### 1. Recursos y forma general de respuesta

- El provider distingue entre recurso individual y recurso de lista.
- Las listas incluyen `filters`, `resultSet` y luego la coleccion principal.
- Las listas pueden venir con filtros aplicados automaticamente por default.
- El provider advierte que no todos los objetos embebidos tienen la misma profundidad en vistas de lista y de detalle.

Implicacion:

- No se debe tipar una lista de partidos como si fuera identica al payload de detalle de partido.
- Para importacion de fixtures, el contrato primario debe basarse en `Competition / Matches` o `Match list`, no en `Match detail`.

### 2. Rate limit y politicas operativas

`policies.html` documenta:

- plan free autenticado: `10 requests/minute`;
- `null` es un valor valido;
- listas vacias son validas;
- el provider usa tipos reales, por ejemplo scores numericos;
- `GET /matches` sin filtros usa por defecto el dia actual en UTC;
- desde v4 se hace `automatic folding` en vistas de lista de partidos para ocultar informacion profunda que no siempre interesa.

Implicacion:

- La importacion de fixtures debe privilegiar endpoints de lista y minimizar requests de detalle.
- El parser debe aceptar `null` en campos de score, group, winner, venue, team data parcial y listas vacias.
- No se debe depender de que un request sin filtros traiga el torneo objetivo; hay que fijar filtros explicitamente.

### 3. Match Resource

`match.html` documenta que un partido:

- pertenece a `competition` y `season`;
- tiene `stage`;
- normalmente tiene `matchday`;
- puede tener `group`;
- incluye `utcDate`, `status`, `lastUpdated`;
- expone `homeTeam` y `awayTeam` con `id`, `name`, `shortName`, `tla`, `crest`.

Tambien documenta:

- `stage` es atributo del partido, no entidad jerarquica;
- `group` tiene enum propio;
- el recurso individual puede incluir mucha informacion profunda adicional no necesaria para la quiniela.

Implicacion:

- `stage`, `group` y `matchday` deben tratarse como datos del fixture, no como derivados adivinados localmente.
- Para el dominio local no hace falta importar lineups, bench, bookings, substitutions ni head2head para materializar fixtures.

### 4. Competition / Matches

`competition.html` documenta que el subrecurso `Competition / Matches` soporta filtros:

- `season`
- `matchday`
- `status`
- `dateFrom`
- `dateTo`
- `stage`
- `group`

Tambien documenta enums de:

- `stage`
- `group`

Implicacion:

- El endpoint natural para importar fixtures de un torneo es `GET /competitions/{code}/matches`, no un loop de `GET /matches/{id}`.
- El provider ya expone informacion suficiente para importar por torneo y luego filtrar por ventana, stage o grupo.

### 5. Score y diferencia entre fixture vs resultado

`overtime.html` documenta:

- `score.fullTime` actua como marcador de referencia;
- durante `IN_PLAY` puede ser marcador corrido;
- cuando `status = FINISHED`, `score.fullTime` representa el marcador final;
- `score.duration` puede ser `REGULAR`, `EXTRA_TIME` o `PENALTY_SHOOTOUT`.

Implicacion:

- Para importacion de fixtures no hace falta persistir toda la semantica de score.
- Para sync de resultados, el dominio actual que usa tiempo reglamentario debe seguir controlando que parte del score adopta.

### 6. Enums oficiales relevantes

`lookup_tables.html` documenta:

- `Match.status`:
  - `SCHEDULED`
  - `TIMED`
  - `IN_PLAY`
  - `PAUSED`
  - `EXTRA_TIME`
  - `PENALTY_SHOOTOUT`
  - `FINISHED`
  - `SUSPENDED`
  - `POSTPONED`
  - `CANCELLED`
  - `AWARDED`
- `Match.stage`:
  - `FINAL`
  - `THIRD_PLACE`
  - `SEMI_FINALS`
  - `QUARTER_FINALS`
  - `LAST_16`
  - `LAST_32`
  - `LAST_64`
  - `ROUND_4`
  - `ROUND_3`
  - `ROUND_2`
  - `ROUND_1`
  - `GROUP_STAGE`
  - `PRELIMINARY_ROUND`
  - `QUALIFICATION`
  - `QUALIFICATION_ROUND_1`
  - `QUALIFICATION_ROUND_2`
  - `QUALIFICATION_ROUND_3`
  - `PLAYOFF_ROUND_1`
  - `PLAYOFF_ROUND_2`
  - `PLAYOFFS`
  - `REGULAR_SEASON`
  - `CLAUSURA`
  - `APERTURA`
  - `CHAMPIONSHIP`
  - `RELEGATION`
  - `RELEGATION_ROUND`
- `Match.group`:
  - `GROUP_A` hasta `GROUP_L`

Implicacion:

- El modelo local no puede asumir que solo existiran grupos + octavos + cuartos + semis + final.
- El mapper de fixtures debe ser explicitamente enum-aware.

## Matriz documental del provider

| Campo/estructura del provider | Significado oficial | Donde aparece | Variabilidad confirmada | Implicacion local |
|---|---|---|---|---|
| `competition.id/code/name/type` | Identidad y tipo de competicion | lista y detalle | estable, subset en listas embebidas | candidato para mapping externo de torneo |
| `season.id/startDate/endDate/currentMatchday/stages` | temporada de la competicion | detalle de match y competicion | puede cambiar por temporada actual | util para validar ventana y stages disponibles |
| `id` de `match` | identificador externo unico del partido | lista y detalle | estable | debe mapear a `Match.externalMatchId` |
| `utcDate` | kickoff oficial UTC | lista y detalle | obligatorio en match documentado | debe mapear a `Match.kickoffAt` |
| `status` | estado del partido segun enum oficial | lista y detalle | puede estar en estados no contemplados hoy por backend | requiere mapping a `Match.status` y reglas de sync |
| `matchday` | jornada/numero dentro del stage o liga | lista y detalle | puede ser `null` | candidato natural para `Match.matchday` |
| `stage` | etapa del torneo | lista y detalle | enum amplio | no debe inferirse; requiere mapping explicito a `Phase` local |
| `group` | grupo del partido | lista y detalle | puede ser `null` o enum `GROUP_X` | no debe colapsarse silenciosamente dentro de `Phase` |
| `lastUpdated` | ultima actualizacion del dato externo | lista y detalle | puede ser `null` segun payload parcial | util para auditoria/diagnostico |
| `homeTeam.id` / `awayTeam.id` | ids externos de equipos | lista y detalle | pueden venir `null` en KO futuros reales | deben mapear a `Team.externalTeamId` cuando existan |
| `homeTeam.name/shortName/tla/crest` | metadata visible del equipo | lista y detalle | profundidad puede variar entre lista y detalle; pueden venir `null` en KO futuros | suficiente para upsert de equipo visible cuando exista |
| `filters.permission` | tier/permisos efectivos del request | listas | depende del plan/token | util para diagnosticar alcance real del token |
| `resultSet` | metadatos de la lista | listas | depende de filtros | util para monitoreo, no para persistencia de dominio |

## Evidencia documental interna ya cerrada

La documentacion propia del proyecto ya habia dejado cerradas estas verdades para `QH-111`:

- el proveedor recomendado para MVP de resultados fue `football-data.org`;
- se validaron por POC los endpoints:
  - `GET /competitions`
  - `GET /competitions/WC`
  - `GET /competitions/WC/matches?season=2026`
  - `GET /matches?dateFrom=...&dateTo=...`
  - `GET /matches/{matchId}`
  - `GET /matches?ids=...`
  - `GET /competitions/WC/teams?season=2026`
- se dejo explicitamente fuera de alcance:
  - creacion automatica de `Match` desde provider;
  - creacion automatica de `Team` desde provider.

Implicacion:

- El gap actual entre sync de resultados e importacion de partidos no es un bug accidental: fue una frontera de alcance deliberada del Sprint 5.

## Evidencia real validada con el token actual

### Hechos confirmados por response real

1. `WC` si esta disponible para el token actual.
2. `WC` viene como `type = CUP`.
3. `currentSeason` del Mundial 2026 ya existe y usa:
   - `id = 2398`
   - `startDate = 2026-06-11`
   - `endDate = 2026-07-19`
4. `GET /competitions/WC/matches` devuelve `104` partidos.
5. En fase de grupos:
   - `stage = GROUP_STAGE`
   - `group = GROUP_A`, `GROUP_B`, etc.
   - `matchday` viene poblado.
   - `homeTeam` y `awayTeam` vienen completos.
6. En fases eliminatorias futuras:
   - aparecen `stage = LAST_32`, `LAST_16`, `QUARTER_FINALS`, `SEMI_FINALS`, `THIRD_PLACE`, `FINAL`;
   - `group = null`;
   - `matchday = null`;
   - `homeTeam` y `awayTeam` vienen completamente `null` en varios partidos futuros.

### Implicacion critica confirmada

No es teorico: el torneo objetivo real **si** trae partidos KO futuros sin equipos definidos.

Eso significa que cualquier estrategia de importacion que exija:

- `homeTeamId` no nulo;
- `awayTeamId` no nulo;

no podra materializar todos los fixtures del Mundial 2026 desde el inicio sin una decision adicional de modelo o de estrategia de importacion.

## Lo que la documentacion oficial y las responses reales ya cierran

Con evidencia oficial + evidencia real ya se puede afirmar:

- el provider tiene endpoints aptos para importar fixtures por competicion;
- el provider diferencia listas vs detalle y no conviene hacer N requests de detalle para poblar fixtures;
- `stage`, `group`, `matchday`, `competition`, `season`, `status`, `utcDate`, `homeTeam`, `awayTeam` existen como conceptos de primer nivel para modelar fixtures;
- el provider permite filtros suficientes para una importacion incremental o por ventana;
- el rate limit free obliga a evitar disenos basados en muchos requests unitarios;
- el torneo objetivo `WC` si esta disponible con el token actual;
- el endpoint correcto para importar fixtures del Mundial es `GET /competitions/WC/matches`;
- la importacion no puede asumir que todos los partidos tienen equipos conocidos al momento de crear el calendario completo.

## Decision cerrada para fixtures KO futuros sin equipos definidos

Decision:

- los fixtures KO futuros **si se importan desde el inicio**;
- no se inventan equipos falsos;
- el modelo local debe permitir que el partido exista aun cuando `homeTeam` y `awayTeam` todavia no esten definidos por el provider;
- adicionalmente, el sistema debe conservar un `slot` o etiqueta visible de clasificacion para cada lado cuando el provider o el mapping funcional lo permita;
- cuando el provider resuelva los equipos reales, se actualiza el mismo fixture local, no se crea otro.

Justificacion:

- evita dejar llaves incompletas en admin y frontend;
- refleja fielmente la realidad del provider para el Mundial 2026;
- evita contaminar la base con equipos fake;
- mantiene estable la identidad del partido a traves del tiempo.

Consecuencia de modelo:

- el modelo local ya no puede asumir que todo `Match` importado tiene equipos definidos desde el primer momento;
- la implementacion debe soportar fixtures incompletos pero validos a nivel calendario.

## Conclusion de este documento

Con documentacion oficial + evidencia documental previa del proyecto + responses reales del token actual ya queda demostrado que:

- `football-data.org v4` si soporta el lado de importar fixtures;
- el diseno actual del backend solo implementa el lado de sincronizar resultados;
- el provider expone suficientes campos para materializar `Team` y `Match` locales cuando la data viene definida;
- la pieza faltante no es descubrir si el provider puede, sino disenar e implementar el flujo local de importacion idempotente;
- y ya quedo cerrada la decision de producto/modelo para importar tambien los KO futuros aunque vengan sin equipos definidos.
