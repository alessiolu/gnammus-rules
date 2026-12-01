---
name: gnammus-go-ecosystem
description: Consulta questo skill quando lavori su codice Go di un microservizio Gnammus che importa i moduli condivisi libs (gitlab.rtlp.it/go-services/libs) o models (gitlab.rtlp.it/go-services/models) — es. tipi gnType, pattern IUS (Field[T], Ignore/Unset/Set), DTO api/*DM, messaggi Kafka (KafkaMessager), content_preparer, liveHydrator, auth SpiceDB, connessione Postgres/pgx/Kafka/S3/Milvus via libs. Attivalo anche quando devi capire o implementare la Preparazione interna (moderazione → traduzione → upload media → pubblicazione) su un servizio DataManager (post, ricette, business, commenti, eventi, gruppi, o qualunque entità UGC), quando devi capire "come si fa" qualcosa di infrastrutturale (log, DB pool, HTTP server/client, auth) o di dominio (Core/Published/Hydrated, moderazione, traduzione) in un servizio Gnammus, o quando fai onboarding su un nuovo servizio.
---

# Ecosistema Go Gnammus — libs & models

Ogni microservizio Go di Gnammus è un repo a sé ma condivide, via Go workspace
(`go.work`), due moduli comuni:

```go
use (
    .          // il servizio stesso
    ./libs     // gitlab.rtlp.it/go-services/libs
    ./models   // gitlab.rtlp.it/go-services/models
)
```

- **`libs`** — utility infrastrutturali (Postgres/pgx, Kafka, S3, HTTP server/client,
  logging, auth SpiceDB, Milvus, shutdown, ...). Nessuna logica di dominio.
- **`models`** — tipi di dominio, DTO API, messaggi Kafka, pattern architetturali
  condivisi (IUS, Core/Published/Hydrated, content_preparer, liveHydrator).

Pattern architetturale ricorrente in ogni servizio: API HTTP (`swaggest/rest`) su DTO
`models/v2/api/<dominio>DM` → entità con tripla Core/Published/Hydrated → comunicazione
async fra servizi via Kafka (`models/v2/messages`) → persistenza Postgres via `pgx` con
codec custom sui tipi `gnType.*` → autorizzazione via SpiceDB (`libs/v2/auth` +
`gnType/acl.Acl`).

## Quando leggere cosa

Non caricare tutto: apri solo il file pertinente al task.

- **Stai inizializzando/toccando infrastruttura** (DB pool, Kafka client, HTTP
  server/client, S3, auth, logging, shutdown) o scrivendo un `usecase.Interactor`
  HTTP (contratto di response, gestione errori/log) → `reference/libs.md`
- **Stai definendo/leggendo un'entità di dominio, un DTO, un messaggio Kafka, il flusso
  di preparazione contenuti o l'hydration live** → `reference/models-overview.md`
- **Stai creando/modificando un tipo `gnType`, o devi capire come funziona
  Set/Unset/Ignore, merge-patch, serializzazione JSON/Postgres di un campo di
  dominio** → `reference/ius-pattern.md` (il pattern più importante e più facile da
  usare male se non capito bene — leggilo per intero se è la prima volta che tocchi
  `gnType`)
- **Stai lavorando su un servizio DataManager** (gestisce/pubblica un'entità UGC:
  post, ricette, business, commenti, eventi, gruppi, ...) e devi capire, implementare
  o debuggare il flusso moderazione → traduzione → upload media → pubblicazione, la
  macchina a stati che lo guida, o applicare lo stesso pattern a una nuova entità →
  `reference/internal-preparation.md` (contiene sia il pattern generico con checklist
  sia postsDM come implementazione di riferimento concreta, con diagrammi)
- **Un'operazione scrive sul DB e deve informare altri servizi** (messaggi Kafka,
  relazioni SpiceDB) e uno stato a metà resterebbe incoerente, oppure stai
  adottando o modificando l'outbox transazionale in un servizio →
  `reference/outbox.md` (quando usarlo, checklist di adozione, errori da evitare)

## Regola pratica

Se stai scrivendo un nuovo tipo in `gnType` o una nuova entità in `api/*DM`, il default
è seguire i pattern esistenti (IUS, Core/Published/Hydrated, convenzioni di naming) —
non inventare varianti locali. Se un caso non sembra rientrare nei pattern esistenti,
segnalalo esplicitamente invece di forzarlo: è probabile che sia un'informazione utile
per chi mantiene `models`/`libs`, non solo un dettaglio del singolo servizio.
