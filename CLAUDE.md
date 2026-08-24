# Gnammus — Contesto di piattaforma

Questo file è importato da ogni servizio (`@~/gnammus/gnammus-rules/CLAUDE.md`).
Contiene le regole valide per TUTTI i servizi. Le regole specifiche di un singolo
servizio vanno nel CLAUDE.md locale del servizio, non qui.

Per i pattern di codice condivisi Go (libs/models, IUS, DTO, Kafka, content
preparation, hydration) NON è tutto qui: vedi lo skill `gnammus-go-ecosystem`
(`skills/gnammus-go-ecosystem/SKILL.md`) — Claude lo attiva da solo quando serve,
non serve richiamarlo esplicitamente.

## Overview

Gnammus è un'app social/community food-focused. Client: Flutter/React Native
(mobile), Next.js (web). Backend: sistema containerizzato di microservizi Go
indipendenti (uno per dominio: business, utenti, ricette, post, commenti,
notifiche, ricerca, moderazione, ...).

## Stack infrastrutturale condiviso

- **DB**: PostgreSQL, accesso via `pgx` (vedi skill go-ecosystem → `libs.md`/
  `ius-pattern.md` per il codec custom sui tipi di dominio)
- **Event bus**: RedPanda (wire-compatibile Kafka) — i servizi Go usano
  `confluent-kafka-go` tramite `libs/kafka_client.go`; ogni messaggio implementa
  `KafkaMessager` (`models/v2/messages`)
- **API Gateway**: KrakenD — unico entrypoint verso i client, instrada verso le
  rotte esposte da ogni servizio (via `swaggest/rest`, vedi `libs/http.go`)
- **Identity provider (autenticazione)**: Keycloak
- **Authorization (relationship-based)**: SpiceDB, tramite `libs/v2/auth` e
  `gnType/acl.Acl` — Keycloak stabilisce *chi sei*, SpiceDB decide *cosa puoi fare*
- **Linguaggio servizi custom**: Go, con `go.work` che aggancia in locale i moduli
  condivisi `libs` e `models` (gitlab.rtlp.it/go-services/*) come working copy

## Principio architetturale: bounded context stretti

Ogni servizio possiede un bounded context chiaro e non lo travalica. Esempio già in
uso:
- `paywall`: SOLO payment processing (proxy verso provider esterni, Stripe al
  momento). Non contiene logica di dominio.
- `certification-manager`: logica di dominio delle certificazioni business, si
  appoggia a `paywall` per tutto ciò che è pagamento.

Quando progetti un nuovo servizio o una nuova feature, la prima domanda è: "questo
pezzo di logica appartiene davvero a questo bounded context, o sto facendo leaking
di dominio in un servizio infrastrutturale (o viceversa)?"

## Convenzioni dati condivise

- **Dual-key convention** su tutte le tabelle esposte via API: `id` INT
  autoincrement per uso interno/FK, `uuid` UUIDv7 per ogni comunicazione API. Non
  esporre mai `id` interi fuori dal servizio.
- Le entità cross-service si referenziano per `uuid`, mai per `id` interno.
- I campi *nullable by design* vanno documentati esplicitamente nello schema (non
  nullable "per pigrizia").
- Per i servizi Go che usano `models/v2/gnType`: la distinzione fra "campo assente",
  "campo nullo" e "campo valorizzato" è gestita dal pattern IUS, non da soluzioni
  ad-hoc — vedi skill go-ecosystem → `ius-pattern.md` prima di introdurre un nuovo
  tipo o una nuova entità.

## Registro servizi

| Servizio | Bounded context | Repo | Note |
|---|---|---|---|
| paywall | payment processing | ... | proxy interno verso Stripe |
| certification-manager | dominio certificazioni business | ... | consuma paywall |
| recipesDM | ricette | ... | |
| postsDM | post | ... | |

## Decisioni aperte (tracciate, non implicite)

- Compliance App Store: possibile obbligo di IAP native per subscription che
  sbloccano feature in-app (Flutter). Verificare eccezione "real-world services".
  Blocca la scelta definitiva Flutter+Stripe per il flusso di pagamento
  subscription.
- Esiste un servizio di invoicing/fatturazione separato, o resta responsabilità di
  paywall?
- Il dato fiscale/di billing richiede versionamento storico?

## ADR

Le decisioni architetturali rilevanti (quelle che vincolano più di un servizio)
vanno in `adr/NNNN-titolo.md`, non solo discusse in chat. Riferimento rapido qui
quando servono al contesto di lavoro quotidiano.
