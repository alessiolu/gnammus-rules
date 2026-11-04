# ADR 0002 — Preparazione interna: pattern unico e obbligatorio per i DataManager

- **Stato**: Accettata — 2026-08-28 (formalizzazione di un pattern già in uso)
- **Ambito**: tutti i servizi DataManager (entità UGC: post/reel, ricette, menu,
  business, commenti, eventi, gruppi, …)
- **Decisori**: team piattaforma Gnammus
- **Correlati**: ADR [0001](0001-save-vs-save-and-publish.md) (trigger di
  ingresso: SAVE vs SAVE-AND-PUBLISH);
  `skills/gnammus-go-ecosystem/reference/internal-preparation.md` (guida
  implementativa + riferimento `postsDM`);
  `skills/gnammus-go-ecosystem/reference/ius-pattern.md`

---

## Contesto

Ogni entità UGC di Gnammus attraversa, prima di essere pubblica, gli stessi
passi: risoluzione menzioni, processing tecnico dei media, moderazione,
traduzione multilingua, upload media su CDN, promozione a snapshot pubblicato.
Storicamente ogni servizio ha implementato questa catena a modo suo (code
ad-hoc, macchine a stati locali, orchestrazione inline nelle chiamate HTTP). Le
conseguenze osservate:

- comportamento divergente a parità di problema (es. quando un'entità entra in
  moderazione, come si gestisce il contenuto rifiutato, se la traduzione è
  bloccante);
- impossibilità di ragionare sul sistema in modo uniforme (ogni servizio va
  letto da zero);
- duplicazione di logica non banale (valutazione soglie di moderazione, reset
  dello stato per campo, re-inclusione dei media già pubblicati in un edit);
- rischio di esporre ai lettori contenuto non ancora approvato, o di avere
  downtime editoriale durante una modifica.

Esistono due componenti condivise che risolvono la catena in modo generico:
`libs/v2/preparable` (fase locale/sincrona) e `models/v2/content_preparer`
(fase Kafka-driven/asincrona). `postsDM` (post/reel) le usa come riferimento
funzionante.

## Decisione

**La Preparazione interna è un contratto architetturale unico e obbligatorio.
Ogni servizio DataManager la implementa aderendo al pattern condiviso, senza
varianti locali.** Un DataManager che non la implementa, o che la reimplementa
in proprio, è non conforme.

### Invarianti

1. **Obbligatorietà.** Nessun DataManager pubblica un'entità UGC bypassando la
   Preparazione interna. Non è opzionale né configurabile per-servizio.

2. **Modello dati: tripla Core / Published / Hydrated.**
   - **Core** (`Editing` o equivalente): il draft modificabile dal
     proprietario, con stato di moderazione/traduzione **per campo**
     (`gnType.TextSource` / `gnType.MediaSource`, pattern IUS).
   - **Published**: snapshot esposto pubblicamente, aggiornato **solo** tramite
     promozione esplicita del Core (`PrepareForPublishing`).
   - **Hydrated**: la vista di lettura (URL firmati, lingua richiesta, dati
     live) — costruita da Published/Core, non fa parte della preparazione.
   Il disaccoppiamento Core/Published è la ragione per cui: (a) non si espone
   mai contenuto non approvato, (b) non c'è downtime editoriale — il Published
   corrente resta servito per tutta la durata di un nuovo giro di preparazione.

3. **Due fasi, due owner di codice.**
   - **Fase 1 — pre-preparazione (locale, sincrona)**: dentro le chiamate HTTP
     `Create`/`Update`/`SetMedia`, tramite `libs/v2/preparable.ContentPreparable`.
     Prepara i testi (menzioni), invia i media nuovi a `mediaDM` per il
     processing tecnico, decide quando l'entità è pronta a entrare in pipeline.
   - **Fase 2 — preparazione (Kafka-driven, asincrona)**: orchestrata da
     `models/v2/content_preparer.PreparationFlow`, **componente generico e
     condiviso che non conosce il dominio**. Guida la sequenza moderazione →
     traduzione → upload video parlando solo con l'interfaccia
     `PreparableEntityService`.

4. **Il contratto sono due interfacce condivise, non le implementazioni.**
   - `libs/v2/preparable.Preparable` sul tipo Core: `GetTaggableTexts`,
     `AnyMediaPending`, `AnyBlockingContent`,
     `GetModeratableTexts`/`GetModeratableMedia`, `GetTranslatableText`,
     `ResetMedia`/`ResetText`/`ResetLocation`, `SetModeration`,
     `SetTranslation`, `PrepareForPublishing`.
   - `models/v2/content_preparer.PreparableEntityService` sul service di
     dominio: `GetModeratables`, `GetTranslatables`, `GetVideosForUpload`,
     `OnModerationResponse`, `OnTranslationResponse`, `OnVideoUploadResponse`,
     `OnPreparationComplete`.
   Un servizio implementa queste interfacce; **non** riscrive l'orchestratore.

5. **Macchina a stati condivisa.**
   `draft → completed → in-preparation → ready-for-publishing → published`
   con la stessa semantica per tutti (dettaglio in
   `internal-preparation.md` §4). Il vocabolario di stato non si personalizza;
   estensioni locali di dominio (es. uno stato `ai-preparation` ortogonale)
   vanno dichiarate esplicitamente come tali, non innestate nella catena.

6. **Gate fase 1 → fase 2: nessun media in sospeso.** L'entità entra in
   preparazione (`Publish()` → `SendToPrepare`) solo quando
   `AnyMediaPending() == false`. Finché un media è
   `pending`/`processing`/`error` (o è un video senza poster pronto), l'entità
   resta in `draft` e la ripartenza avviene solo via webhook `SetMedia` di
   `mediaDM`.

7. **Promozione Core → Published solo in `ready-for-publishing`.**
   `OnPreparationComplete` → `SetStatus("ready-for-publishing")` →
   `Editing.PrepareForPublishing(...)` scrive `Published` (promuove solo testo
   approvato/tradotto e media approvati; re-include i media già pubblicati non
   toccati dall'edit). La transizione a `published` è demandata a un consumer
   esterno della tabella `publish_requests` (scheduling), non al metodo di
   preparazione.

8. **Topic Kafka: condivisi al broker, filtrati per entità.** I 7 topic della
   preparazione (`KAFKA_PREPARE_CONTENT_TOPIC`, `KAFKA_MODERATOR_TOPIC`,
   `KAFKA_MODERATED_CONTENT_TOPIC`, `KAFKA_TRANSLATOR_TOPIC`,
   `KAFKA_TRANSLATED_CONTENT_TOPIC`, `KAFKA_UPLOAD_VIDEO_TOPIC`,
   `KAFKA_UPLOADED_VIDEO_TOPIC`) sono condivisi a livello di broker; i messaggi
   di domini diversi si distinguono per header `type`/`Type`. Ogni servizio
   configura in `main.go` il proprio set di topic e il proprio
   `content_preparer.NewPreparationFlow` con `EntityType` dedicato. Non si
   riusa il flow di un altro dominio.

9. **Delega ai bounded context.** Quando la decisione "se/quando pubblicare" o
   la proprietà delle ACL appartiene a un altro dominio (contenuto dentro un
   gruppo → `groupsDM`), il DataManager **notifica e si ferma**, non duplica
   quella logica. Coerente con il principio "bounded context stretti"
   (`CLAUDE.md`).

10. **Gli step asincroni lunghi sono bloccanti o fire-and-forget per scelta
    esplicita.** Oggi l'upload video su CDN è fire-and-forget: l'entità
    raggiunge `published` senza attendere la CDN, e `OnVideoUploadResponse` è
    un no-op. Un nuovo DataManager con uno step lungo proprio deve **dichiarare
    esplicitamente** se blocca la pubblicazione, non lasciarlo implicito.

### Ambito escluso da questo ADR

- Il **trigger di ingresso** in preparazione (l'utente vuole solo salvare o
  anche pubblicare) è governato da ADR [0001](0001-save-vs-save-and-publish.md).
- La **forma delle response di lettura** (Hydrated) non è parte della
  preparazione; resta responsabilità del livello di hydration del servizio.

## Alternative considerate

- **Lasciare a ogni servizio la propria implementazione** (status quo pre-
  pattern) — scartato: divergenza, duplicazione, nessuna base comune per
  ragionare sul sistema, bug ricorrenti (contenuto non approvato esposto,
  downtime editoriale).
- **Un servizio "preparation-manager" centralizzato** che possiede l'intera
  catena per tutte le entità — scartato: violerebbe i bounded context (la
  conoscenza della struttura dell'entità e delle sue regole di dominio starebbe
  fuori dal servizio che la possiede); il modello attuale tiene
  l'orchestrazione generica e condivisa ma lascia al servizio la navigazione
  della propria entità tramite le due interfacce.
- **Preparazione tutta sincrona dentro le chiamate HTTP** — scartato:
  moderazione e traduzione sono operazioni esterne, lente e con backpressure;
  vanno gestite via bus di eventi.
- **Macchina a stati per-dominio** — scartato: rende impossibile la lettura
  uniforme e complica l'integrazione con i consumer esterni (scheduler dei
  `publish_requests`, `groupsDM`).

## Conseguenze

### Positive
- Comportamento uniforme e prevedibile su tutti i DataManager; un solo modello
  mentale.
- Nessuna esposizione di contenuto non approvato; nessun downtime editoriale
  durante gli edit (garantito dal disaccoppiamento Core/Published).
- La logica non banale (soglie di moderazione, reset per campo, re-inclusione
  media) vive una volta sola nelle componenti condivise.
- Una nuova entità si aggancia seguendo la checklist di
  `internal-preparation.md` §10, senza reinventare l'orchestrazione.

### Negative / costi
- Ogni DataManager deve modellare l'entità con la tripla Core/Published/Hydrated
  e implementare due interfacce non piccole — costo di ingresso non trascurabile.
- Le componenti condivise (`libs/v2/preparable`, `models/v2/content_preparer`)
  sono un punto di accoppiamento: un cambiamento va coordinato con tutti i
  consumer.
- Il pattern è documentato principalmente per esempio (`postsDM`); un servizio
  che devia se ne accorge tardi, in review. Mitigazione: checklist §10 +
  conformità tracciata qui sotto.

## Conformità

| Servizio | Stato | Note |
|---|---|---|
| postsDM | **conforme, implementazione di riferimento** | post e reel: stessa entità, distinti solo da `flavour`. |
| menusDM | conforme | tripla Core/Published, due fasi, `SetStatus`, delega gruppi non applicabile. |
| recipesDM | **parzialmente conforme — allineamento pianificato** | tripla e interfacce presenti, ma: macchina a stati reimplementata localmente (`RecipeFlow`) invece di `Publish()`/`GetFlowTriggers`; promozione e `SetStatus` disallineati; `liveHydrator` non invocato. Piano: `recipes-data-manager-v2/doc-op/resync-app.md` (Fasi 2–4). |
| recipe_clusters (in recipesDM) | **conforme con eccezione dichiarata — in sviluppo** | Eccezione all'invariante 7: `OnPreparationComplete` scrive `Published`, `published` e `published_at` in un solo `UPDATE`, senza `ready-for-publishing`, `publish_requests` né consumer esterno. Motivo: il cluster ha solo un nome e non ha pubblicazione programmata, ricerca, fan-out né snippet. Dettagli: `data-managers/recipes/doc-op/issues/010-cluster-ricette/data-model.md`. |
| altri DataManager futuri | devono nascere conformi | seguire `internal-preparation.md` §10. |

## Riferimenti

- `skills/gnammus-go-ecosystem/reference/internal-preparation.md` — pattern
  generico, riferimento `postsDM` passo-passo, diagrammi, checklist §10 per una
  nuova entità.
- `skills/gnammus-go-ecosystem/reference/ius-pattern.md` — pattern IUS per i
  campi Core/Published.
- `skills/gnammus-go-ecosystem/reference/models-overview.md` — package
  `api/<dominio>DM` e tripla Core/Published/Hydrated.
- `libs/v2/preparable` — `ContentPreparable`, interfaccia `Preparable`.
- `models/v2/content_preparer` — `PreparationFlow`, interfaccia
  `PreparableEntityService`.
- ADR [0001](0001-save-vs-save-and-publish.md) — trigger di ingresso.
