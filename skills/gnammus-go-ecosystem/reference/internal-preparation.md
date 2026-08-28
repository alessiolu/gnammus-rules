# Preparazione interna — pattern per servizi DataManager

> **Cos'è un "servizio DataManager"**: un servizio Gnammus responsabile della
> gestione e pubblicazione di un'entità di tipo UGC (post, ricette, business,
> commenti, eventi, gruppi, ...). La **Preparazione interna** è il processo
> standard, obbligatorio per ogni DataManager, che porta un'entità da "appena
> creata" a "pubblicata": moderazione → traduzione → upload media → promozione
> a Published. Non è un dettaglio implementativo di un singolo servizio: è un
> contratto architetturale che ogni nuovo DataManager deve rispettare (vedi
> CLAUDE.md → sezione "Servizi DataManager").

Questo documento ha due livelli di lettura:
1. **Pattern generico e riusabile** (vocabolario, due fasi, checklist §10) —
   leggilo per capire il concetto o per applicarlo a una nuova entità.
2. **Implementazione di riferimento concreta: `postsDM`** (post/reel) — usala
   come esempio funzionante quando implementi o debuggi il pattern su un
   servizio reale. Post e reel condividono esattamente la stessa entità e lo
   stesso flusso: sono distinti solo dal campo `flavour`, non da logica
   diversa.

## 1. Vocabolario

| Termine | Significato |
|---|---|
| **Core** | Il draft modificabile dal proprietario, con stato di moderazione/traduzione per campo (via `gnType.TextSource`/`MediaSource`). In postsDM: `postsDM.Editing`. |
| **Published** | Snapshot esposto pubblicamente, aggiornato solo quando il Core viene promosso (`PrepareForPublishing`). In postsDM: `postsDM.Published`. |
| **Hydrated** | Le response di lettura (`GetResponse`/`GetForUpdateResponse`), costruite da Published/Core con URL firmati, testo nella lingua richiesta, dati live (like/commenti/bookmark). Non fa parte della preparazione, è solo la vista finale in lettura. |
| **`status`** | Colonna che guida l'intero processo con una macchina a stati (vedi §4). |
| **Preparable** | Interfaccia (`libs/v2/preparable.Preparable`) che il tipo Core deve implementare: espone i metodi per estrarre/resettare/applicare moderazione e traduzione su ogni campo testo/media. |
| **PreparableEntityService** | Interfaccia (`models/v2/content_preparer.PreparableEntityService`) che il service di dominio deve implementare: è il contratto per agganciarsi al flusso Kafka-driven di preparazione. |

## 2. Panoramica: due fasi distinte

Il processo è diviso in due fasi concettualmente separate, con owner di
codice diversi:

1. **Pre-preparazione (locale, sincrona)** — gestita da `services.Service` +
   `libs/v2/preparable.ContentPreparable`. Succede dentro le chiamate HTTP
   `Create`/`Update`/`SetMedia`: prepara i testi (menzioni), invia i nuovi
   media a `mediaDM` per il processing tecnico (dimensioni, aspect ratio,
   poster) e decide se/quando l'entità è pronta per entrare nella pipeline di
   preparazione vera e propria.
2. **Preparazione (Kafka-driven, asincrona)** — orchestrata da
   `models/v2/content_preparer.PreparationFlow`, componente condiviso e
   generico che non conosce nulla del dominio specifico: guida la sequenza
   moderazione → traduzione → upload video parlando solo con l'interfaccia
   `PreparableEntityService`.

```mermaid
flowchart LR
    A["Create / Update\n(HTTP)"] -->|media nuovi| B["mediaDM\n(processing tecnico)"]
    B -->|"webhook\nSetMedia"| A
    A -->|tutti i media pronti| C["Publish()\nstatus: completed → in-preparation"]
    C -->|"SendToPrepare\n(Kafka)"| D["content_preparer.PreparationFlow"]
    D --> E[Moderazione]
    E --> F[Traduzione]
    F --> G["Upload video\n(fire-and-forget)"]
    G -->|OnPreparationComplete| H["status: ready-for-publishing\nEditing → Published"]
    H --> I["SetStatus(published)\nACL + search ingestion"]
```

---

## Implementazione di riferimento: postsDM (post/reel)

### 3. Fase 1 — Pre-preparazione (Create / Update / SetMedia)

Codice: `services/service.go` (`Create`, `Update`, `SetMedia`), appoggiato a
`libs/v2/preparable.ContentPreparable`.

#### 3.1 `Create`

1. Se il post nasce dentro un gruppo (`groupUuid` set), viene prima
   registrato in `group_contents` (pending) via `groupsDM.CreateContent` —
   se questa chiamata fallisce, la creazione del post viene abortita (non
   deve mai esistere un post "orfano" rispetto all'approvazione del gruppo).
2. Si costruisce `Editing` (Media, Content, Location, Recipes, Acl).
3. `ContentPreparable.PrepareTexts(&editing, subject)` — per ogni campo
   `TextSource` valorizzato, risolve/valida le menzioni (`@utente`) usando
   `mention_utils`, marcando il testo come non taggabile se il path non è
   tra i `GetTaggableTexts()` dell'entità (per i post tutti i testi sono
   taggabili).
4. Il post viene inserito con `status = "draft"` e `Published` vuoto ma
   `Set` (placeholder).
5. Viene impostata la relazione SpiceDB `owner` sull'oggetto `post:<uuid>`.
6. `ContentPreparable.GetFlowTriggers(&editing)` ispeziona per riflessione
   (`utils.Flatten`) tutti i campi `MediaSource`/`PosterSource` dell'entità e
   ritorna due flag:
   - `shouldBeSentToMDM` — esiste almeno un media con `Status` non ancora
     impostato (mai processato da mediaDM);
   - `shouldBePrepared` — esiste almeno un media già processato (o nessun
     media) e quindi pronto per entrare in preparazione.
7. Se `shouldBeSentToMDM`: `ContentPreparable.ProcessNewMedia` pubblica un
   messaggio `messages.NewMedia` per ogni media/poster non ancora processato
   sul topic `KAFKA_NEW_MEDIA_TOPIC` (consumato da `mediaDM`), e marca
   localmente quel campo come `status = "pending"`. Altrimenti (nessun media
   da inviare a MDM): `status = "completed"`.
8. Il post viene aggiornato in DB con l'`Editing` risultante e lo `status`
   appena calcolato.
9. Se **nessun** media è ancora "in sospeso" (`!Editing.AnyMediaPending()` —
   vedi §3.3), si chiama subito `Service.Publish(uuid, publishAt)`, che
   innesca la fase 2 (vedi §4).

`Update` segue la stessa logica, con due differenze:

- prima di ripreparare i testi, chiama `ContentPreparable.ResetSource`, che
  resetta (torna "pending") lo stato di moderazione/traduzione di
  testo/location e lo stato dei soli media **non ancora pubblicati**
  (`media.Reset()`); i media già presenti in `Published` restano intonsi a
  meno che non abbiano un poster non ancora processato — solo quello viene
  resettato. Questo evita di dover ri-approvare da zero un media già live
  per una modifica che non lo tocca.
- se l'update non introduce alcun contenuto nuovo da processare
  (`!shouldBeSentToMDM && !shouldBePrepared`), la funzione si ferma qui
  senza toccare `status` (nessuna riga da preparare).

#### 3.2 `SetMedia` — webhook di mediaDM

Endpoint interno `POST /internal/posts/{uuid}/media`, chiamato da mediaDM
quando il processing tecnico di un singolo media (dimensioni, aspect ratio,
generazione poster per i video, ...) è completo.

1. Applica il risultato nel campo corrispondente di `Editing`
   (`Editing.SetMedia(path, media)`).
2. Se, dopo l'aggiornamento, **nessun** media è più "in sospeso"
   (`AnyMediaPending() == false`): imposta `status = "completed"` e chiama
   `Service.Publish` — è questo il punto in cui, per un post con media, si
   passa dalla fase 1 alla fase 2 (per un post senza media, questo accade già
   dentro `Create`, vedi sopra).

#### 3.3 `Editing.AnyMediaPending()` — il gate fra fase 1 e fase 2

Un media è "in sospeso" (e quindi blocca l'ingresso in preparazione) se:

- il suo `status` è `pending`, `processing` o `error`, **oppure**
- è un video senza poster ancora impostato, **oppure**
- il poster esiste ma il suo `status` è `pending`/`processing`/`error`.

Finché anche un solo media è in questo stato, l'entità resta in `draft` e non
entra mai nella pipeline Kafka di preparazione.

### 4. La macchina a stati di `posts.status`

```mermaid
stateDiagram-v2
    [*] --> draft: Create
    draft --> completed: SetMedia (tutti i media pronti)\noppure nessun media da processare
    completed --> in-preparation: Publish() → SendToPrepare
    in-preparation --> completed: OnModerationResponse\n(contenuto rifiutato, mai pubblicato prima)
    in-preparation --> ready-for-publishing: OnPreparationComplete
    ready-for-publishing --> published: SetStatus("published")\n(scheduler esterno / publish_requests)
    published --> published: nuovo Update → nuovo giro di preparazione\n(status torna a completed/in-preparation)
```

Note sulla macchina a stati:

- **`draft`**: entità creata ma con almeno un media ancora da processare
  tecnicamente (dimensioni/poster). `Publish()` chiamato in questo stato è un
  no-op (log di warning) — la ripartenza avviene solo tramite il webhook
  `SetMedia`.
- **`completed`**: tutti i media sono pronti, ma il contenuto non è ancora
  passato per moderazione/traduzione. È lo stato che innesca l'ingresso nella
  pipeline: `Publish()` in questo stato produce `SendToPrepare` e porta lo
  stato a `in-preparation`.
- **`in-preparation`**: la pipeline Kafka (moderazione → traduzione → video)
  è in corso. `Publish()` chiamato di nuovo in questo stato viene
  esplicitamente rifiutato (errore) — non si può ripubblicare un'entità che
  sta già preparando.
- **`ready-for-publishing`**: la pipeline ha completato con successo
  (`OnPreparationComplete`); il Core è stato promosso a Published tramite
  `PrepareForPublishing` (vedi §6). Se l'entità è schedulata (`publishAt` nel
  futuro), viene aggiunto/aggiornato nella tabella `publish_requests`
  (`SetToPublishRequest`) affinché uno scheduler esterno la porti a
  `published` al momento giusto; se l'entità appartiene a un gruppo, la
  decisione di pubblicare passa a `groupsDM` (vedi §7).
- **`published`**: stato terminale "vivo". Un nuovo `Update` fa ripartire da
  capo la fase 1/2 (torna a `completed`/`in-preparation`), ma — punto
  importante — il contenuto già Published resta visibile e servibile per
  tutta la durata della nuova preparazione: il pattern Core/Published è
  pensato apposta per non avere downtime editoriale durante una modifica.

### 5. Fase 2 — `content_preparer.PreparationFlow` (Kafka-driven)

Componente **generico e condiviso** (`models/v2/content_preparer`, non
specifico di postsDM): sa orchestrare gli step ma non sa nulla del dominio.
Parla col servizio solo tramite l'interfaccia `PreparableEntityService`
(implementata da `services.Service`) e tramite 4 topic Kafka configurati in
`main.go`:

| Config (`content_preparer.Config`) | Env var | Ruolo |
|---|---|---|
| `PrepareContentTopic` | `KAFKA_PREPARE_CONTENT_TOPIC` | **consumato**: trigger di ingresso (`SendToPrepare`) |
| `StartModerationTopic` | `KAFKA_MODERATOR_TOPIC` | **prodotto**: richiesta di moderazione |
| `ModeratedResultTopic` | `KAFKA_MODERATED_CONTENT_TOPIC` | **consumato**: esito moderazione |
| `StartTranslationTopic` | `KAFKA_TRANSLATOR_TOPIC` | **prodotto**: richiesta di traduzione |
| `TranslatedResultTopic` | `KAFKA_TRANSLATED_CONTENT_TOPIC` | **consumato**: esito traduzione |
| `StartVideoUploadTopic` | `KAFKA_UPLOAD_VIDEO_TOPIC` | **prodotto**: richiesta di upload su CDN video |
| `VideoUploadedResultTopic` | `KAFKA_UPLOADED_VIDEO_TOPIC` | **consumato**: esito upload CDN |

Un singolo `KafkaClient` multi-topic (`libs.NewKafkaClientMulti`) consuma
tutti e 4 i topic "in ingresso" per questo flow. (Nota terminologica: i topic
sono "Kafka" per naming — vedi CLAUDE.md — girano fisicamente su RedPanda.)

#### 5.1 Step 1 — Ingresso (`onPrepare`)

Consuma `SendToPrepare` (prodotto da `Service.sendToPrepare` in `Publish()`,
header `type` = entity type per filtrare messaggi di altre entità sullo
stesso topic condiviso). Chiama `Prepare(uuid)` → `sendModeration(uuid)`.

#### 5.2 Step 2 — Moderazione

1. `EntityService.GetModeratables(uuid)` → per postsDM:
   `Editing.GetModeratableTexts()` (testi con `Auto.Status == "pending"`) e
   `Editing.GetModeratableMedia()` (media/poster con `Status ==
   "processed"`).
2. Se non c'è nulla da moderare → **skip diretto** allo step di traduzione
   (`sendTranslation`).
3. Altrimenti pubblica `ModerationMessage{Texts, Media, Key: uuid, Topic:
   StartModerationTopic, OutputTopic: ModeratedResultTopic}` e aspetta la
   risposta sul topic di output.
4. Alla risposta (`ModerationResultMessage`, mappa `path → gnType.Moderation`
   per testi e media), il flow chiama
   `EntityService.OnModerationResponse(message)`, che per postsDM:
   - applica `Editing.SetModeration(texts, media, eval)` (dove `eval` è
     `content_preparer.EvaluateModerationWithDefaultThreshold`, la funzione
     condivisa che trasforma gli score di moderazione in uno stato
     `approved`/`rejected`/`error`);
   - se il post **non è mai stato pubblicato prima** e il risultato contiene
     contenuto bloccante (`AnyBlockingContent()` — testo/media/poster in
     stato `rejected` o `error`): riporta `status = "completed"` e decide
     **Abort** (la pipeline si ferma, il post resta in attesa che il
     proprietario corregga il contenuto e lo ri-pubblichi);
   - se invece il post è già pubblicato (si tratta di un edit a un post
     live), il contenuto bloccante **non** interrompe il flusso: si
     prosegue comunque (il contenuto già live resta servito finché non
     arriva una promozione valida);
   - se ci sono media nel risultato, chiama `UpdateMedia` per notificare a
     `mediaDM` (client HTTP) lo stato aggiornato dei media moderati;
   - persiste `Editing` (+ eventuale nuovo `Status`) con un **singolo**
     `repo.Update` (fix recente: prima erano due update separati, con una
     finestra in cui media aggiornati e stato potevano disallinearsi).
5. Decisione `Continue` → il flow chiama `sendTranslation(uuid)`. Decisione
   `Abort` → il flow si ferma qui, non fa nulla (il post resta `completed`,
   pronto per un nuovo giro quando l'owner corregge e ripubblica).

#### 5.3 Step 3 — Traduzione

1. `EntityService.GetTranslatables(uuid)` → `Editing.GetTranslatableText()`:
   solo i testi il cui `Auto.Status == "approved"` (quindi **solo** testi
   che hanno superato la moderazione).
2. Se non c'è nulla da tradurre → skip diretto a `sendUploadVideos`.
3. Altrimenti pubblica `TranslateContentMessage` (un `TranslationInput{To:
   [en-us,it-it,de-de,fr-fr,pt-pt,es-es], Text}` per ogni path) su
   `StartTranslationTopic`.
4. Alla risposta (`TranslationResultMessage`, mappa `path.auto →
   TranslationDataValue`), `EntityService.OnTranslationResponse` applica
   `Editing.SetTranslation(translations)` (popola le lingue mancanti e marca
   `Auto.Status = "translated"`), persiste, e ritorna sempre `Continue`
   (nessuna condizione di abort su questo step per i post).
5. Il flow chiama `sendUploadVideos(uuid)`.

#### 5.4 Step 4 — Upload video (fire-and-forget)

1. `EntityService.GetVideosForUpload(uuid)` → `Editing.GetUploadableVideos()`
   filtrato ulteriormente da `repo.CheckCdnUploadedMedia` (verifica se il
   media ha già un `video_guid` CDN in colonna `media.cdn_data`): solo video
   di tipo `Video`, con `Status == "approved"`, non ancora presenti sulla
   CDN.
2. Se non ce ne sono → si passa direttamente a `onPreparationComplete`.
3. Se ce ne sono, il flow pubblica `VideoCDNUploadMessage` su
   `StartVideoUploadTopic` **e comunque, subito dopo, chiama
   `onPreparationComplete` senza aspettare la risposta**.

   > ⚠️ **Punto architetturale non ovvio**: l'upload dei video sulla CDN è
   > *fire-and-forget* rispetto allo stato di pubblicazione. Il post passa a
   > `ready-for-publishing`/`published` indipendentemente dal fatto che
   > l'upload CDN sia già concluso. Coerentemente,
   > `Service.OnVideoUploadResponse` (che consuma l'esito su
   > `VideoUploadedResultTopic`) è oggi un **no-op**: riceve il risultato ma
   > non lo applica a nessun campo e ritorna sempre `Continue`. Se in futuro
   > serve bloccare la pubblicazione finché il video non è effettivamente
   > sulla CDN, va implementata qui.

#### 5.5 Step 5 — Completamento

`onPreparationComplete` chiama `EntityService.OnPreparationComplete(uuid)`,
che per postsDM è semplicemente:

```go
func (s *Service) OnPreparationComplete(ctx context.Context, uuid gnType.Uuid) error {
	return s.SetStatus(ctx, uuid, gnType.NewString("ready-for-publishing", gnType.Set))
}
```

Questo chiude il cerchio con `Service.SetStatus` (§6).

### 6. `SetStatus("ready-for-publishing")` — promozione Core → Published

Punto in cui `Editing` viene effettivamente promosso a `Published`:

1. Se il post è già `published`, no-op (già pubblicato, nulla da fare).
2. Se `PublishAt` non è impostato, viene impostato a "adesso".
3. `postStatus.Published = post.Editing.PrepareForPublishing(post.Published.Value.Media)`:
   per ogni campo testo/location chiama `PrepareForPublishing()` (promuove
   solo il testo nello stato approvato/tradotto); per i media, chiama
   `MediaSourceList.PrepareForPublishing()` (promuove solo i media approvati)
   e re-include eventuali media già pubblicati in precedenza che non sono
   stati toccati in questo giro (evita di "perdere" media già live che non
   facevano parte dell'edit corrente).
4. Persistenza (`repo.Update`) di `Editing` + nuovo `Published` + `Status`.
5. Se il post appartiene a un gruppo (`GetGroupContentStatus`), la decisione
   di avanzare non è locale: si notifica `groupsDM` via `ContentPublication`
   e ci si ferma (vedi §7). Altrimenti, se `PublishAt` è impostato, il post
   viene inserito/aggiornato in `publish_requests` (`SetToPublishRequest`) —
   la transizione effettiva a `published` è demandata a un consumer esterno
   di quella tabella (schedulazione), non a questo metodo.

### 7. `SetStatus("published")` — pubblicazione effettiva

Chiamato dall'esterno (scheduler dei `publish_requests`, o direttamente per
gruppi via `groupsDM`) quando è il momento di rendere il post effettivamente
pubblico:

1. Imposta `PublishedAt`/`EditedAt` a "adesso" se non già presenti, e fa
   `Unset()` di `PublishAt` (lo scheduling è concluso).
2. **ACL**: se il post è di un gruppo, l'ownership delle relazioni SpiceDB è
   di `groupsDM` (che le imposta secondo le regole del gruppo) — questo
   servizio non tocca le relazioni. Se non è di un gruppo, costruisce le
   relazioni da `Editing.Acl` (`acl.ToRelationSets`) e le sincronizza
   (`authClient.UpsertRelations`).
3. Dopo la persistenza, se lo stato risultante è `published` e `Published` è
   effettivamente `Set`, viene inviato un messaggio di
   `sendToSearchIngestion` (indicizzazione full-text/ricerca).

> Nota a margine: esiste anche `Service.sendToPoiIngestion` (invio della
> geolocalizzazione al servizio geo), ma **non risulta chiamato da nessun
> punto del flusso attuale** — codice presente ma orfano; da verificare se
> l'ingestion POI dei post è effettivamente prevista o se la funzione è
> residua di una fase precedente.

### 8. Caso particolare: contenuto in un gruppo

Quando un post/reel appartiene a un gruppo, la proprietà del "quando/se
pubblicare" e delle ACL passa a `groupsDM`:

- alla creazione, il contenuto viene registrato in `group_contents` come
  `pending` (`Service.createGroupContent`), prima ancora di persistere il
  post;
- quando il post raggiunge `ready-for-publishing` o `published`, invece
  delle azioni locali (publish_requests / ACL SpiceDB dirette), questo
  servizio notifica `groupsDM.ContentPublication` e si ferma — è `groupsDM`
  a decidere se/quando far avanzare lo stato del contenuto (approvazione di
  un moderatore del gruppo) e a possedere le relazioni ACL risultanti.

Questo è l'esempio concreto, nel codice, del principio "bounded context
stretti" (vedi CLAUDE.md): postsDM non duplica la logica di
approvazione/ACL dei gruppi, la delega interamente.

### 9. Diagramma di sequenza end-to-end (caso: post con un video, fuori da un gruppo)

```mermaid
sequenceDiagram
    participant Client
    participant PostsDM as postsDM (Service)
    participant MediaDM as mediaDM
    participant Kafka
    participant Prep as content_preparer.PreparationFlow
    participant Mod as Moderation service (esterno)
    participant Trn as Translation service (esterno)
    participant CDN as Video CDN service (esterno)

    Client->>PostsDM: POST /posts (Create)
    PostsDM->>PostsDM: PrepareTexts (mentions)
    PostsDM->>PostsDM: status = draft, GetFlowTriggers
    PostsDM->>Kafka: NewMedia (KAFKA_NEW_MEDIA_TOPIC)
    Kafka->>MediaDM: processing tecnico
    MediaDM-->>PostsDM: POST /internal/posts/{uuid}/media (webhook)
    PostsDM->>PostsDM: AnyMediaPending() == false → status = completed
    PostsDM->>PostsDM: Publish()
    PostsDM->>Kafka: SendToPrepare
    PostsDM->>PostsDM: status = in-preparation

    Kafka->>Prep: onPrepare
    Prep->>PostsDM: GetModeratables
    Prep->>Kafka: ModerationMessage
    Kafka->>Mod: modera testo/media
    Mod-->>Kafka: ModerationResultMessage
    Kafka->>Prep: onModerationResponse
    Prep->>PostsDM: OnModerationResponse → Continue

    Prep->>PostsDM: GetTranslatables
    Prep->>Kafka: TranslateContentMessage
    Kafka->>Trn: traduce
    Trn-->>Kafka: TranslationResultMessage
    Kafka->>Prep: onTranslationResponse
    Prep->>PostsDM: OnTranslationResponse → Continue

    Prep->>PostsDM: GetVideosForUpload
    Prep->>Kafka: VideoCDNUploadMessage
    Note over Prep,PostsDM: fire-and-forget: non si attende CDN
    Prep->>PostsDM: OnPreparationComplete
    PostsDM->>PostsDM: SetStatus(ready-for-publishing)\nEditing → Published

    Kafka-->>CDN: upload video (background)
    CDN-->>Kafka: VideoCDNOutputMessage
    Kafka->>Prep: onVideoUploadResponse
    Prep->>PostsDM: OnVideoUploadResponse (no-op)

    Note over PostsDM: publish_requests scheduler (esterno a questo diagramma)
    PostsDM->>PostsDM: SetStatus(published)
    PostsDM->>Kafka: EntitySearchIngestion
```

## 10. Checklist — applicare lo stesso pattern a una nuova entità

Per agganciare una nuova entità Gnammus (es. un evento, una ricetta) allo
stesso meccanismo di preparazione:

1. Modellare l'entità con la tripla **Core (`Editing` o equivalente) /
   Published / Hydrated**, usando `gnType.Field[T]` per ogni campo (pattern
   IUS, vedi `ius-pattern.md`) — mai varianti locali.
2. Implementare **`libs/v2/preparable.Preparable`** sul tipo Core:
   `GetTaggableTexts`, `AnyMediaPending`, `AnyBlockingContent`,
   `GetModeratableTexts`/`GetModeratableMedia`, `GetTranslatableText`,
   `ResetMedia`/`ResetText`/`ResetLocation`, `SetModeration`,
   `SetTranslation`. Questi metodi sono la superficie che sia
   `ContentPreparable` (fase 1) sia (indirettamente, tramite il service)
   `PreparationFlow` (fase 2) usano per navigare l'entità senza conoscerne
   la struttura interna.
3. Nel service di dominio, implementare
   **`models/v2/content_preparer.PreparableEntityService`**:
   `GetModeratables`, `GetTranslatables`, `GetVideosForUpload`,
   `OnModerationResponse`, `OnTranslationResponse`, `OnVideoUploadResponse`,
   `OnPreparationComplete`. `OnPreparationComplete` tipicamente chiude il
   cerchio chiamando la propria `SetStatus("ready-for-publishing", ...)`.
4. In `main.go`, istanziare `preparable.NewContentPreparable` (fase 1,
   `libs`) e `content_preparer.NewPreparationFlow` (fase 2, `models`) con i
   propri topic dedicati (non riusare i topic di un altro dominio — sono
   condivisi solo a livello di broker, filtrati per header `type`/`Type`
   dell'entità).
5. Definire la propria macchina a stati (`draft` → ... → `published`) e i
   punti di innesco (`Publish()`), rispecchiando la logica "entra in
   preparazione solo quando non c'è più nulla in sospeso lato media" già
   vista in §3.3 — è il punto che più spesso richiede di essere adattato al
   dominio specifico (es. un'entità senza media salta parte della fase 1).
6. Decidere esplicitamente, a differenza di quanto oggi accade per i video
   nei post (§5.4), se il proprio step "asincrono lungo" (se presente) deve
   essere bloccante o fire-and-forget rispetto alla pubblicazione — non
   lasciarlo implicito.
