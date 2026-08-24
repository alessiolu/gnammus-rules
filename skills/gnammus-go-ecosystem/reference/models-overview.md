# `models` — tipi di dominio condivisi

Root package `models/v2`, repository *condiviso da tutti i microservizi*: contiene
molti package non usati da ogni singolo servizio (es. un servizio "business"
tipicamente non usa `api/recipesDM` se non per referenziare entità correlate).

| Package | Ruolo |
|---|---|
| `gnType/` | **Tipi di base condivisi** — il cuore del pattern IUS (vedi `ius-pattern.md`), da cui derivano tutti i tipi di dominio (stringhe, numeri, date, media, testo multi-lingua, moderazione, ACL, ...). |
| `gnType/acl` | Tipo `Acl` (visibilità + whitelist/blacklist) e sua conversione in relazioni SpiceDB (`ToRelationSets`, `ToRelationSyncItem`). |
| `gnType/commons`, `gnType/geo`, `gnType/faq`, `gnType/opening`, `gnType/lookup`, `gnType/errorcode`, ... | Sotto-package con tipi di dominio riutilizzabili trasversalmente: bookmark/like/commento "generici", geolocalizzazione, FAQ, orari di apertura, lookup di categorie/servizi, codici di errore standardizzati. |
| `api/*DM` | DTO delle API pubbliche/interne, uno per dominio (`businessDM`, `usersDM`, `postsDM`, `commentsDM`, `eventsDM`, `recipesDM`, `tagsDM`, `cartDM`, `groupsDM`, `feedComposer`, `reporter`, `moderator`, `GeoService`, `systemDM`, `interaction`, `internalApi`, `mediaDM`, `notificationsService`, `searchService`, `commons`). Ogni servizio importa solo i sottopacchetti che gli servono (i propri più quelli delle entità con cui interagisce). |
| `messages/` | Payload dei messaggi scambiati via Kafka fra servizi (moderazione, traduzione, upload video, ingestion ricerca, eventi di interazione, inviti, email, ...). Ogni messaggio implementa `libs.KafkaMessager`. |
| `prepare/` | Stato e transizioni della pipeline di *content preparation* (validazione campi obbligatori, individuazione media da processare, decisione se completare/attendere il flusso). |
| `content_preparer/` | Orchestratore Kafka-driven del flusso di preparazione contenuti: moderazione → traduzione → upload video → completamento, guidato dall'interfaccia `PreparableEntityService` che ogni servizio implementa per la propria entità. |
| `liveHydrator/` | Arricchimento "live" delle entità con dati provenienti da altri domini al momento della lettura (follower, like, bookmark, commenti, owner, ...), tramite interfacce client (`liveHydrator/interfaces`) e tipi di supporto (`liveHydrator/types`). |
| `repo/` | Repository condivisi (follower, owner, post, ricette, bookmark, interazioni) usati dal `liveHydrator` per recuperare dati da altri domini. Da non confondere con i repository specifici del singolo servizio (quelli restano nel repository del servizio). |
| `mention_utils/` | Parsing delle menzioni (`@utente`) nei testi UGC. |
| `utils/` | Funzioni di riflessione generiche su tipi `gnType`: `Flatten`/`Unflatten`/`SetValueFromPath` per navigare un'entità per *path* stringa (es. `"faq.<uuid>.data.question"`), utility su media (`media.go`, `media_pub.go`). |
| `gnTest/` | Helper condivisi per i test dei vari servizi. |

## Il subset tipicamente usato da un servizio di dominio

Un servizio concentrato su una singola entità (es. un business, un utente, una
ricetta) userà tipicamente: `gnType` (sempre), il proprio `api/<dominio>DM`, i
package `api/*DM` delle entità correlate (per riferimenti/DTO cross-dominio),
`messages`, `prepare`, `content_preparer`, `liveHydrator`, `repo`, `utils`.

## DTO pattern: `api/*DM`

Ogni dominio ha un package `api/<nome>DM` con file convenzionalmente chiamati
`components.go` (definizione delle entità, tipicamente con la tripla
Core/Published/Hydrated — vedi `ius-pattern.md`), più file per singole
operazioni/endpoint (`preparation.go`, `deletion.go`, ...). Questo pattern non è
specifico di un singolo servizio: si ritrova identico in `businessDM`, `groupsDM`,
`postsDM` e altri — è la convenzione con cui ogni dominio Gnammus modella le proprie
entità.

## `messages/` — contratti Kafka

Ogni struct in `messages/` implementa:

```go
type KafkaMessager interface {
    ToKafkaMessage() (*kafka.Message, error)
    FromKafkaMessage(message *kafka.Message) error
}
```

I messaggi tipizzano sia il payload (spesso mappe `map[string]gnType.X` per
rappresentare "path → valore", coerente col pattern IUS/merge-patch) sia gli header
Kafka (via `MarshalText`/`UnmarshalText` di `gnType.Field[T]`), inclusi campi come
topic di origine/destinazione e tipo di entità.

## `liveHydrator/` — arricchimento "live"

`LiveHydrator.Hydrate` accetta qualunque valore che implementi
`interfaces.Hydratable`; l'entità può opzionalmente implementare interfacce
aggiuntive (`HydratableOwner`, `HydratableLikes`, `HydratableFollowers`,
`HydratableComments`, `HydratableBookmarks`, ...) per abilitare l'arricchimento del
corrispondente aspetto — ogni servizio "opt-in" solo agli aspetti che gli servono,
senza implementare tutta l'interfaccia. Sotto il cofano, l'hydrator chiama client
verso altri servizi (follower, interazioni, commenti, bookmark, owner) definiti come
interfacce in `liveHydrator/interfaces`.

## `content_preparer/` + `libs/preparable` — il flusso di preparazione contenuti

Pattern trasversale più importante dopo IUS: ogni entità con contenuti UGC (testo
e/o media) passa attraverso una pipeline asincrona a step, guidata da Kafka, prima di
poter considerarsi "pronta":

```
moderazione testo/media → traduzione testo → upload/processing video → completamento
```

- Il servizio implementa `content_preparer.PreparableEntityService`
  (`OnModerationResponse`, `OnTranslationResponse`, `OnVideoUploadResponse`,
  `OnPreparationComplete`, `GetModeratables`, `GetTranslatables`,
  `GetVideosForUpload`) per la propria entità.
- `content_preparer.PreparationFlow` orchestra i passaggi: se un'entità non ha
  contenuti moderabili/traducibili/video da caricare in un certo step, lo salta
  automaticamente e passa allo step successivo (`sendModeration` →
  `sendTranslation` → `sendUploadVideos` → `onPreparationComplete`).
- Ogni step produce un messaggio Kafka tipizzato (`messages.ModerationMessage`,
  `messages.TranslateContentMessage`, `messages.VideoCDNUploadMessage`) e attende la
  risposta sul topic di output configurato.
- La decisione se continuare o interrompere il flusso dopo una risposta è
  incapsulata nel tipo `PreparationFlowDecision` (`Continue` o un'interruzione, es.
  contenuto rifiutato in moderazione).
- `libs/v2/preparable.Preparable` è il contratto lato-entità complementare: espone
  i metodi per estrarre testi/media moderabili/traducibili e per resettarli/applicare
  moderazione e traduzione (`GetModeratableTexts`, `GetModeratableMedia`,
  `GetTranslatableText`, `ResetMedia`, `ResetText`, `SetModeration`,
  `SetTranslation`, ...).

Questo disaccoppia completamente la logica di moderazione/traduzione/video (gestita
da servizi esterni dedicati) dalla logica di dominio: ogni servizio deve solo
"raccogliere" i propri campi moderabili/traducibili e "applicare" il risultato
quando arriva, seguendo il contratto comune.
