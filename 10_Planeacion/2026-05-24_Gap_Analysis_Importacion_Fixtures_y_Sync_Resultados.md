# Gap analysis: importacion de fixtures + sync de resultados

## Objetivo

Contrastar el estado real del backend actual contra el flujo de producto deseado:

1. jalar todos los partidos desde el provider externo;
2. sincronizarlos al modelo local de partidos;
3. despues sincronizar resultados oficiales sobre esos partidos ya materializados.

## Fuentes usadas

- `../06_Integraciones/2026-05-24_Research_Provider_Fixtures_Football_Data.md`
- `src/modules/matches/application/match-repository.ts`
- `src/modules/matches/infrastructure/prisma-match-repository.ts`
- `src/modules/matches/http/routes.ts`
- `src/modules/results/infrastructure/football-data-result-sync-provider.ts`
- `src/modules/results/application/results-batch-sync-service.ts`
- `src/modules/results/http/routes.ts`
- `prisma/schema.prisma`
- `prisma/seed/generators/e2e.ts`

## Diagnostico ejecutivo

El backend actual **si** sabe sincronizar resultados oficiales de partidos ya mapeados, pero **no** sabe importar fixtures/partidos desde `football-data.org` a `Team` y `Match`.

Por lo tanto:

- el flujo “sincronizar partidos” entendido como “traer partidos nuevos del provider” **no existe hoy**;
- el flujo “sincronizar resultados” **si existe**, pero depende de que ya exista un `Match` local con `externalProvider` + `externalMatchId`.

## Capacidad requerida vs capacidad actual

| Capacidad requerida por producto | Estado actual | Evidencia | Conclusion |
|---|---|---|---|
| Listar partidos visibles al frontend | existe | `matches/http/routes.ts`, `matches/prisma-match-repository.ts` | cubierto solo para lectura |
| Importar fixtures desde provider | no existe | `MatchRepository` solo expone `findById` y `listVisible` | gap funcional real |
| Upsert de `Match` por `externalMatchId` | no existe | no hay metodo de escritura ni endpoint | gap de repositorio y de API |
| Upsert de `Team` por `externalTeamId` | no existe como flujo de importacion | schema si soporta `externalProvider` + `externalTeamId` | gap de servicio/caso de uso |
| Sync de resultado por partido | existe | `POST /matches/:matchId/result/sync` | cubierto |
| Sync batch de resultados pendientes | existe | `POST /admin/results/sync-pending` | cubierto |
| Candidatos batch solo entre matches mapeados | existe | `results-batch-sync-service.ts` y repositorios de results | confirma dependencia de mapping previo |
| Persistir ids externos de match | existe | `Match.externalProvider`, `Match.externalMatchId` | cubierto |
| Persistir ids externos de team | existe | `Team.externalProvider`, `Team.externalTeamId` | cubierto |
| Modelar matchday local | existe | `Match.matchday` | cubierto parcialmente |
| Modelar group por partido | no existe | `Match` no tiene campo para grupo | gap de modelo si producto lo necesita |
| Mapear `stage` externo a `Phase` local | no existe explicitamente | solo existe `Phase` interna manual | gap de dominio/configuracion |
| Materializar torneo desde `competition` externa | no existe explicitamente | `Tournament` no tiene mapping externo | gap de dominio/configuracion |

## Estado real del modelo actual

### Lo que ya ayuda

`prisma/schema.prisma` ya tiene:

- `Team.externalProvider`
- `Team.externalTeamId`
- `Match.externalProvider`
- `Match.externalMatchId`
- `Match.matchday`
- `Team.shortName`
- `Team.crestUrl`

Eso significa que el schema actual ya tiene una base suficiente para:

- vincular teams con ids del provider;
- vincular matches con ids del provider;
- guardar jornada.

### Lo que falta en el modelo

El schema actual no tiene:

- mapping externo de `Tournament`;
- mapping externo de `Phase`;
- campo de grupo por partido;
- politica formal para distinguir `Team.code`, `Team.fifaCode` y codigos externos canonicos.

Adicionalmente, el schema actual exige:

- `homeTeamId` no nulo;
- `awayTeamId` no nulo.

Esto choca directamente con la evidencia real de `WC`, donde varios partidos KO futuros vienen desde el provider con `homeTeam` y `awayTeam` completamente `null`.

## Mapping provider -> modelo local

| Provider | Modelo local propuesto | Estado actual | Tipo de gap |
|---|---|---|---|
| `competition.code/id/name` | `Tournament` | no hay mapping externo en `Tournament` | decision de dominio + codigo |
| `season.id/startDate/endDate` | metadata de importacion o validacion del torneo | no modelado en torneo/match | decision de alcance |
| `match.id` | `Match.externalMatchId` | soportado | cubierto |
| `utcDate` | `Match.kickoffAt` | soportado en lectura/escritura general | cubierto cuando exista import |
| `status` | `Match.status` | mapper existe solo en provider de resultados | gap si se importa fixture y se quiere status inicial |
| `matchday` | `Match.matchday` | soportado | cubierto |
| `stage` | `Phase` local | no existe mapping formal | gap de dominio + codigo |
| `group` | nuevo campo en `Match` o metadata equivalente | no soportado | gap de modelo |
| `homeTeam.id`, `awayTeam.id` | `Team.externalTeamId` | soportado en schema, no en flujo | gap de importacion |
| `homeTeam.name`, `awayTeam.name` | `Team.name` | soportado | cubierto cuando exista import |
| `homeTeam.shortName`, `awayTeam.shortName` | `Team.shortName` | soportado | cubierto cuando exista import |
| `homeTeam.crest`, `awayTeam.crest` | `Team.crestUrl` | soportado | cubierto cuando exista import |
| `homeTeam.tla`, `awayTeam.tla` | `Team.fifaCode` o `Team.code` | no hay decision cerrada | decision de dominio |

## Hallazgos importantes del backend actual

### 1. El modulo `matches` hoy es solo lectura

`src/modules/matches/application/match-repository.ts` solo define:

- `findById`
- `listVisible`

No existe:

- `findByExternalMatchId`
- `upsertExternalMatch`
- `createMatch`
- `updateMatchFromProvider`

Conclusion:

- no hay infraestructura actual para importar fixtures.

### 2. El modulo `results` asume mapping previo

El flujo actual de sync:

- recibe un `matchId` local;
- busca su mapping externo;
- llama al provider por `externalMatchId`;
- decide si crea/actualiza/omite el `Result`.

El batch manual de resultados tambien filtra candidatos desde matches locales ya mapeados.

Conclusion:

- el sistema actual no descubre partidos nuevos;
- solo actualiza resultado de partidos ya existentes.

### 3. La documentacion previa ya habia excluido este alcance

La documentacion de Sprint 5 y de integraciones ya habia cerrado:

- no crear `Match` automaticamente desde provider;
- no crear `Team` automaticamente desde provider.

Conclusion:

- el gap actual es una capacidad faltante deliberada, no un bug accidental.

### 4. Seeds y fixtures de prueba no representan codigos canonicos de pais

`prisma/seed/generators/e2e.ts` usa ejemplos como:

- `E2GUA`
- `E2MEX`
- `E2ARG`

Conclusion:

- `Team.code` y `fifaCode` no deben reinterpretarse hoy como estandar canonico de pais/ISO sin cambio deliberado.

### 5. El modelo actual no puede importar todo el Mundial 2026 “tal cual”

La response real de `GET /competitions/WC/matches` confirma que:

- los partidos de grupos vienen con equipos definidos;
- varios partidos KO futuros (`LAST_32`, `LAST_16`, `QUARTER_FINALS`, `SEMI_FINALS`, `THIRD_PLACE`, `FINAL`) vienen con `homeTeam` y `awayTeam` nulos.

Conclusion:

- con el schema actual, no se puede materializar directamente el calendario completo del Mundial 2026 en `Match` sin una decision adicional.

## Decisiones cerradas con evidencia

### Decision 1: el producto necesita dos flujos separados

Veredicto:

- **si**, deben existir dos flujos distintos:
  1. `importar / actualizar partidos`
  2. `sincronizar resultados`

Por que:

- el provider y el backend resuelven dos problemas distintos;
- mezclar ambos en un solo caso de uso vuelve opaco el estado del sistema;
- hoy el backend ya tiene bien separada la segunda mitad.

### Decision 2: la fuente de verdad del mapping externo

Veredicto:

- `Match.externalProvider + Match.externalMatchId` debe seguir siendo la identidad externa del partido;
- `Team.externalProvider + Team.externalTeamId` debe seguir siendo la identidad externa del equipo.

Por que:

- el schema ya lo soporta;
- la documentacion del proyecto ya lo habia cerrado;
- evita heuristicas por nombre.

### Decision 3: `Phase` no debe deducirse libremente desde strings sueltos

Veredicto:

- `stage` del provider debe mapearse explicitamente a `Phase` local mediante reglas cerradas por torneo/provider.

Por que:

- el enum oficial de `stage` es mas amplio que el conjunto actual de fases visibles del producto;
- `Phase` local hoy es catalogo funcional del torneo, no un simple espejo textual del provider.

### Decision 4: `group` no debe colapsarse dentro de `Phase`

Veredicto:

- si el producto necesita saber a que grupo pertenece cada juego, se requiere un campo por partido, no reusar `Phase.name`.

Por que:

- “Grupos” es etapa;
- “Grupo A/B/C...” es subdivision dentro de esa etapa;
- mezclar ambos conceptos duplicaria fases y complica filtros.

### Decision 5: `Team.code` y `fifaCode` no son hoy el canonico del provider

Veredicto:

- no deben usarse como identidad externa primaria del provider;
- la identidad externa primaria debe seguir siendo `externalTeamId`.

Por que:

- seeds y datos de prueba ya demuestran que `code` puede ser interno/fake;
- el provider ya da `team.id` estable;
- `tla` sirve como metadata visible, no como id estable suficiente.

### Decision 6: el boton admin no debe representar dos responsabilidades ambiguas

Veredicto:

- si hoy existe un boton llamado “sincronizar partidos”, debe diferenciarse semanticamente de “sincronizar resultados”.

Opciones validas:

1. un boton `Importar/actualizar partidos` y otro `Sincronizar resultados`;
2. un flujo compuesto visible como dos pasos.

No recomendable:

- un solo boton con nombre ambiguo que haga cosas distintas segun estado interno.

### Decision 7: el primer slice de importacion debe ser manual admin antes que scheduler obligatorio

Veredicto:

- la primera implementacion deberia exponer una accion administrativa manual e idempotente;
- scheduler/cron puede agregarse despues.

Por que:

- reduce riesgo operativo inicial;
- facilita verificar mapping y calidad del import;
- respeta el limite bajo del provider.

### Decision 8: estrategia cerrada para KO futuros sin equipos definidos

Veredicto:

- los fixtures KO futuros **si se importan desde el inicio**;
- no se inventan equipos falsos;
- el modelo local debe permitir partidos sin `homeTeam` y `awayTeam` definidos temporalmente;
- el sistema debe guardar `slots` o etiquetas visibles de clasificacion por lado cuando aplique;
- cuando el provider resuelva los equipos reales, se actualiza el mismo partido local.

Lo que ya esta probado:

- el provider si entrega esos fixtures;
- los entrega con equipos nulos;
- el schema actual no acepta `homeTeamId`/`awayTeamId` nulos.

Por lo tanto, la implementacion debe adaptarse a esa estrategia en vez de retrasar la importacion del bracket.

Justificacion:

- permite mostrar el calendario completo desde el inicio;
- evita que admin opere con llaves incompletas;
- evita datos falsos;
- mantiene estable el mismo `Match` a traves de la evolucion del bracket.

## Cambios de backend que implicaria resolver el gap

### Nuevas capacidades minimas

1. provider de fixtures
2. servicio de importacion de fixtures
3. repositorio de escritura/upsert para `Team`
4. repositorio de escritura/upsert para `Match`
5. mapping explicito `competition -> Tournament`
6. mapping explicito `stage -> Phase`
7. soporte de fixtures KO sin equipos definidos aun
8. campo para grupo por partido si el producto lo necesita
9. endpoint admin para importar fixtures
10. auditoria operativa de corrida de importacion

### Superficie tecnica minima propuesta

- interface `ExternalFixtureProvider`
- implementacion `FootballDataFixtureProvider`
- servicio `ImportExternalFixturesService`
- endpoint admin estilo `POST /admin/matches/import-fixtures`

## Tickets derivados recomendados

1. Disenar y documentar mapping `competition -> Tournament` y `stage -> Phase`.
2. Agregar soporte de grupo por partido en el modelo local si UX lo necesita.
3. Implementar provider de fixtures desde `football-data.org`.
4. Implementar upsert idempotente de `Team` desde provider.
5. Implementar upsert idempotente de `Match` desde provider.
6. Adaptar el modelo para soportar fixtures KO futuros sin equipos definidos.
7. Exponer endpoint admin de importacion de fixtures y separar su UX del sync de resultados.

## Conclusion binaria

**Ya se puede planear implementacion.**

Ya esta cerrado el gap conceptual y tecnico:

- que si existe hoy;
- que no existe hoy;
- que pieza exacta falta construir;
- y cual es la principal restriccion real del provider para el Mundial 2026.

La principal implicacion de diseno ya quedo cerrada: importar tambien los KO futuros y soportarlos en el modelo aunque sus equipos aun no esten definidos.
