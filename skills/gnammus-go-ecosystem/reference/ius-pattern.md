# Il pattern IUS: concetti fondamentali

`models/v2/gnType` è il pacchetto più importante da capire prima di lavorare su
qualunque servizio Gnammus: definisce come i dati di dominio vengono rappresentati,
validati, serializzati (JSON/HTTP) e persistiti (Postgres) in modo uniforme in tutto
l'ecosistema.

## Il problema che risolve

In Go un tipo a valore (`string`, `int`, ...) non distingue "valore assente" da
"valore zero": `""` e `0` sono indistinguibili da "il client non ha inviato questo
campo". Questo è un problema quando si implementa JSON Merge Patch (RFC 7396), dove
un'API deve distinguere tre casi per ogni campo di una richiesta `PATCH`:

1. campo assente dal payload → non toccare il valore esistente
2. campo presente con valore `null` → azzerare/cancellare il valore esistente
3. campo presente con un valore → aggiornare il valore

## `Ius` e `Field[T]`

```go
// gnType/ius.go
type Ius int
const (
    Ignore Ius = iota // campo assente → non aggiornare (default zero-value)
    Unset              // campo esplicitamente null → azzerare
    Set                // campo con un valore → aggiornare
)

// gnType/field.go
type Field[T any] struct {
    Value T
    Ius   Ius
}
```

Ogni tipo di dominio è definito componendo `Field[T]` via embedding:

```go
type String struct { Field[string] }
type Int    struct { Field[int] }
type Uuid   struct { Field[uuid.UUID] }
type Time   struct { Field[time.Time] }
```

e implementa l'interfaccia comune:

```go
type IUSer interface {
    IsIgnore() bool
    IsUnset() bool
    IsSet() bool
    GetValue() interface{}
}
```

`Ignore` è lo zero-value di `Ius`: un `Field[T]{}` dichiarato senza inizializzazione è
automaticamente `Ignore`, coerente con "campo non presente".

**Costruttori**: ogni tipo espone un costruttore `NewX(value, ius)` (es.
`gnType.NewString("foo", gnType.Set)`, `gnType.NewMedia(mediaValue, gnType.Unset)`).

**Mutatori a runtime**: `Ignore()`, `Unset()`, `Set()` (metodi su puntatore) cambiano
lo stato IUS di un campo già istanziato; `Ignore()`/`Unset()` azzerano anche `Value`.

## Come viene applicato lungo lo stack

- **JSON (HTTP request/response)**: `Field[T].UnmarshalJSON` interpreta `null` come
  `Unset`, l'assenza della chiave nel JSON lascia il default Go (`Ignore`), un valore
  concreto diventa `Set` — con validazione automatica se `T` implementa `Validator`
  (`Validate() error`). In scrittura, `MarshalJSON` → `MarshalStruct` applica la
  stessa logica (vedi sotto).
- **Header HTTP**: `UnmarshalText`/`MarshalText` popolano gli stessi tipi da header di
  richiesta, con conversioni dedicate per `uuid.UUID`, `time.Time`, tipi numerici,
  enum stringa (es. `EntityTypeValue`).
- **PostgreSQL (pgx)**: ogni tipo scalare ha un file `*_pgx.go` che implementa
  `pgtype.TextScanner`/`pgtype.TextValuer` e registra un `Codec` custom su una
  `pgtype.Map` (via `RegisterX(tm)`, aggregate in `gnType.RegisterTypes(tm)` —
  tipicamente chiamata una volta all'avvio del servizio dopo la creazione del pool,
  vedi `libs.md` → `pg.go`). Questo permette a `pgx` di leggere/scrivere colonne
  `NULL` come `Unset` e valori concreti come `Set`, sia su colonne singole sia (via
  marshalling JSON) su colonne `jsonb`, abilitando un vero merge-patch a livello DB.
- **JSON Schema (OpenAPI)**: `Field[T].JSONSchemaBytes()` + `InlineJSONSchema()`
  permettono a `swaggest/jsonschema-go` di generare uno schema OpenAPI coerente per
  la UI Swagger esposta da ogni servizio (`libs.md` → `http.go`, endpoint `/docs`).

## Composizione tipica di un'entità: Core → Published → Hydrated

Le entità di dominio in tutto l'ecosistema (non solo in un servizio specifico: il
pattern si ritrova identico in `businessDM`, `groupsDM`, `postsDM`, ...) seguono uno
schema concettuale a tre livelli:

- **`Core`** — dati "sorgente"/draft, modificabili dal proprietario, con stato di
  moderazione/traduzione per ogni campo testuale/media (`TextSource`/`MediaSource`,
  vedi sotto).
- **`Published`** — snapshot effettivamente esposto al pubblico, aggiornato solo
  quando i dati del `Core` superano moderazione/traduzione (tipicamente via un metodo
  `PrepareForPublishing` sui campi `TextSource`/`MediaSource`, che promuove solo i
  campi approvati e "ignora" il resto).
- **`Hydrated`** (o `CoreResponse`) — vista arricchita per il client (URL firmati per
  i media, testo nella lingua richiesta, riferimenti risolti), costruita da metodi
  `ToHydrated` a partire da `Core` o `Published`.

Ogni tipo scalare/composto porta con sé questa trasformazione: es. `MediaSource` ha
`PrepareForPublishing()` (promuove a pubblico solo se lo stato è "approved") e
`ToHydrated(url, posterUrl)` (produce `MediaSourceHydrated` risolvendo l'URL firmato).
`TextSource` ha l'equivalente `PrepareForPublishing()`/`ToHydrated(locale, ...)`.

## Tipi composti notevoli in `gnType`

- **`String`, `Int`, `Float`, `Bool`, `Time`, `Uuid`** — scalari base, ciascuno con
  variante `_pgx.go` per l'integrazione Postgres.
- **`TextSource`** — testo multi-lingua con stato di traduzione/moderazione per
  lingua: un campo per stato "sorgente" (`Auto`, popolato dall'utente prima della
  traduzione) e uno per ciascuna lingua supportata (`Nt`=not-translatable,
  `Miss`=lingua mancante/fallback, `EnUs`, `ItIt`, `DeDe`, `EsEs`, `FrFr`, `PtPt`),
  ognuno un `LanguageSource` con testo UGC, testo tradotto (`Mt`), stato
  (pending/approved/rejected/translated/error) e `Moderation`. Espone metodi per
  applicare/resettare moderazione e traduzione (`SetModeration`, `SetTranslation`,
  `PrepareForPublishing`, `ToHydrated`, `Reset`/`ResetText`).
- **`MediaSource`** — rappresenta un media (immagine/video) con path di storage,
  dimensioni, aspect ratio, eventuale `Poster` (frame di anteprima per i video),
  stato di processing (`MediaProcess`: aspect ratio calcolato, presenza audio) e
  `Moderation`. Stati tipici: `pending`/`uploading`/`processed`/`approved`/`error`/
  `rejected` (costanti `MediaPending`, `MediaApproved`, ...). `MediaSourceList` è una
  mappa `uuid → MediaSourceListItem` (con `Position` per l'ordinamento) usata per
  gallerie di media.
- **`Moderation`** — esito della moderazione automatica/manuale di un contenuto
  (punteggi per provider: AWS, Hive, Azure, Google, punteggio aggregato `Global`),
  usato sia da `TextSource` sia da `MediaSource`.
- **`Translation`/`TranslationData`** — dati di traduzione automatica in ingresso dal
  servizio di traduzione, mappati sui campi lingua di `TextSource` tramite
  `SetTranslation`.
- **`Contacts`, `Quantity`, `Calendar`, `Subject`, `EntityType`, `InteractionType`,
  `MediaType`, `MediaAspect`** — tipi di dominio più specifici, sempre nella stessa
  forma `Field[T]` con IUS.
- **Sotto-package `gnType/acl`** — `Acl{Visibility, Whitelist, Blacklist}`, con
  conversione verso relazioni SpiceDB (`ToRelationSets`/`ToRelationSyncItem`) in base
  a `Visibility` (`public`/`private`/`followers`): è il ponte fra il dato di dominio
  e il sistema di autorizzazione esterno (`libs/v2/auth`).
- **Sotto-package `gnType/geo`, `gnType/faq`, `gnType/opening`, `gnType/lookup`,
  `gnType/commons`, `gnType/errorcode`** — tipi di dominio trasversali riutilizzati da
  più entità: geolocalizzazione, liste FAQ (`map[uuid]FaqSourceListItem`), orari di
  apertura, lookup di categorie/servizi, entità "generiche" (bookmark/like/commento/
  tracelog) e codici di errore standardizzati dell'ecosistema.

## `MarshalStruct`: il motore della serializzazione JSON

`ius.go` definisce `MarshalStruct(obj IUSer)`, richiamata da `Field[T].MarshalJSON()`:

- se `obj.IsUnset()` → scrive `null`
- se `obj.IsIgnore()` → non scrive nulla (torna `nil, nil` — il campo va omesso dal
  JSON risultante)
- se `obj.IsSet()` → itera per riflessione i campi esportati del `Value` sottostante,
  costruendo una `map[string]interface{}`; per ogni campo che implementa `IUSer`
  salta esplicitamente quelli in stato `Ignore` prima di inserirli nella mappa, poi
  marshalla la mappa con `json.Marshal`.

Questo è ciò che permette a un'entità di serializzare "solo i campi effettivamente
valorizzati" quando serve (patch parziali) e l'oggetto completo quando serve
(risposte di lettura), usando lo stesso tipo Go per entrambi gli scenari.

> ⚠️ **Nota di cautela nota agli autori** (`ius.go`, commento `TODO gestire il campo
> isIgnore se l'oggetto parent non implementa IUSer`): il filtro dei campi `Ignore`
> avviene solo quando il genitore passa attraverso `MarshalStruct`. Uno struct "nudo"
> che contenga un campo `gnType.X` senza essere esso stesso avvolto in
> `Field[XValue]`, oppure uno slice/map di elementi `IUSer` con un elemento in stato
> `Ignore`, fa sì che `encoding/json` chiami `MarshalJSON()` direttamente sul campo
> `Ignore`, che ritorna zero byte — causando un errore di marshalling sull'intero
> oggetto padre. La convenzione (ogni struct di dominio avvolta in `Field[XValue]`)
> evita il problema per disciplina, non per garanzia del compilatore: da tenere a
> mente quando si introducono nuovi tipi o nuovi campi in `gnType`/`api/*DM`.

## Convenzioni per aggiungere un nuovo tipo `gnType`

Dal `README.md` del package (`models/v2/gnType/README.md`):

- ogni tipo deve implementare `Marshaler`/`Unmarshaler` (JSON) per gestire la
  conversione fra JSON e tipo Go — in pratica, componendo `Field[T]`, questo arriva
  gratis via embedding;
- ogni tipo deve implementare `jsonschema.RawExposer` per esporre il proprio JSON
  Schema (anche questo arriva da `Field[T].JSONSchemaBytes()` se non sovrascritto);
- i tipi complessi (media, poster, ...) implementano `jsonschema.SchemaInliner` per
  gestire schemi annidati;
- chi usa tipi `gnType` dentro altre struct (es. un messaggio Kafka) deve
  implementare `InlineJSONSchema()` sulla propria struct per la corretta generazione
  dello schema.

## In sintesi, perché IUS è centrale

- **Un solo tipo per tre casistiche d'uso**: lettura, scrittura parziale via
  merge-patch, colonna DB — evita DTO separati per request/response/persistenza.
- **Validazione integrata**: `UnmarshalJSON`/`UnmarshalText` invocano automaticamente
  `Validator.Validate()` se il tipo lo implementa.
- **Uniformità totale del dominio**: qualunque entità Gnammus condivide la stessa
  "forma" concettuale (Core/Published/Hydrated + IUS), il che riduce il carico
  cognitivo per chi lavora su più servizi/domini dell'ecosistema.
- **Un unico punto di navigazione per riflessione** (`models/v2/utils.Flatten`/
  `SetValueFromPath`) invece di logica ad-hoc ripetuta per ogni campo testuale/media,
  usato ad es. dal flusso di preparazione contenuti per applicare
  moderazione/traduzione per path (es. `"faq.<uuid>.data.question"`).
