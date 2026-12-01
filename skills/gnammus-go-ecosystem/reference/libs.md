# `libs` — utility infrastrutturali condivise

Package Go `libs`, root del modulo. Funzionalità trasversali richiamate da ogni
servizio nel proprio `main.go`/`server.go` per inizializzare le proprie dipendenze.
Non contiene tipi di dominio: se un file importa `models/v2/gnType`, lo fa solo per
adattare un'infrastruttura generica (es. codec Postgres) ai tipi di dominio, non per
definirne di nuovi.

| File | Ruolo |
|---|---|
| `logger.go` | Inizializza `log/slog` a livello di package (`init()`), configurabile via env var `LOG_LEVEL` (`DEBUG`/`INFO`/`WARNING`/`ERROR`, default `WARNING`) e `LOG_HANDLER` (`TEXT`/`JSON`). Supporta anche un backend Zap opzionale (`LOG_BACKEND=ZAP`). Tutti i servizi devono loggare con `log/slog`, non con altri logger. |
| `pg.go` | `DbConfig` + `NewDbPool` per creare un `*pgxpool.Pool` verso Postgres, con `search_path` impostato sullo schema del servizio. Definisce `PgxPoolInterface` (sottoinsieme mockabile dei metodi usati: `Query`, `QueryRow`, `Exec`, `Begin`, `Close`) usata nei test/mock dei repository, e `DBTX` (`Begin`, `Query`, `QueryRow`, `Exec`), l'interfaccia comune a `*pgxpool.Pool` e `pgx.Tx` con cui un repository lavora sia sul pool sia dentro una transazione (unità di lavoro). |
| `kafka_client.go` | `KafkaClient` (wrapper su `confluent-kafka-go`), `KafkaClientInterface` (`Consume`, `Produce`, `ProduceMessager`, `CommitMessage`, `Close`) e l'interfaccia `KafkaMessager` (`ToKafkaMessage`/`FromKafkaMessage`) che ogni messaggio Kafka del servizio deve implementare per poter essere prodotto/consumato in modo uniforme. |
| `http.go` | `HttpService` (server HTTP basato su `swaggest/rest`/`swaggest/usecase`, con generazione automatica di OpenAPI/Swagger UI su `/docs`), `HttpInterface`/`HttpClientInterface` (client HTTP con propagazione header, retry via `go-retryablehttp`) e `NewRequest` per costruire richieste tipizzate a partire dai DTO in `models/v2/api`. |
| `S3.go` | `S3Interface`/`S3Client`, wrapper su Minio SDK per l'accesso a bucket S3-compatibili (pubblico, privato, temporaneo, archivio) usati per lo storage dei media. |
| `auth/` | Client per il servizio di autorizzazione basato su **SpiceDB** (`authzed-go`). Espone `AuthInterface` per check permessi e set/delete relazioni, tipi `Relation`/`ObjectType`/`Visibility` (`public`/`private`/`followers`) e un mock per i test. È il livello sotto `gnType/acl.Acl` (vedi `ius-pattern.md` §acl). `UpsertRelations` calcola le differenze su una lettura con la consistenza di default; `UpsertRelationsFullyConsistent` (metodo di `*AuthClient`, non in `AuthInterface`) su una lettura `fully_consistent`, per scritture ravvicinate sullo stesso oggetto. |
| `converter/` | Sistema di conversione/normalizzazione di unità di misura (dimensioni, sistemi, unità, soglie), con cache in memoria caricata da Postgres all'avvio (`LocalConverter.Initialize`). Usato ovunque servano quantità (`gnType.Quantity`) espresse in unità diverse. |
| `content_parser/` | Parsing di testo UGC: estrazione hashtag, tag `<gnm type="..." uuid="...">testo</gnm>` (menzioni/entità linkate nei testi), "flatten" del testo per il full-text-search. Usato da `gnType.String`/`TextSource` (`ToSimpleText`, `FlattenString`) e dal flusso di preparazione contenuti. |
| `outbox/` | **Outbox transazionale** (ADR 0004): `Enqueue` scrive i messaggi nella tabella `<servizio>_outbox` dentro la transazione delle scritture di dominio, `NewRelay`/`Start`/`Close` li consegna (Kafka con `KafkaHandler`, handler propri), `GetStats` e log stabili per l'osservabilità. Sottopacchetto `outbox/spicedb`: scritture SpiceDB tramite l'outbox (`Upsert`, `RemoveAll`, `Handler`). Quando e come adottarlo → `outbox.md`; uso → `libs/v2/outbox/README.it.md`. |
| `mentions/` | Riscrittura delle menzioni salvate nei testi (claim e rollback del claim di un placeholder): `Retarget` cambia tipo e uuid dei tag di un'entità con un solo `UPDATE` sulle colonne con i testi, `Handle` applica un comando `mentions-retarget` ai contenuti dichiarati dal DM, `ReindexInSearch` reindicizza dopo la riscrittura. Vedi `libs/v2/mentions/README.md`. |
| `preparable/` | Interfaccia `Preparable` + `ContentPreparable`: contratto che un'entità di dominio deve rispettare per poter passare attraverso il flusso di preparazione contenuti (moderazione → traduzione → upload video), decorato con capacità Kafka/auth. Il flusso vero e proprio vive in `models/v2/content_preparer` (vedi `models-overview.md`). |
| `entity_analysis/` | Interfaccia `Analyzable`/`AnomalyControl` e struct `Analyses` (media persi, errori, moderazione persa, traduzione persa, rifiuti) per diagnosticare anomalie su un'entità dopo il flusso di preparazione. |
| `lookup/` | Query di lettura sulla tabella condivisa `lu_entity_features` (lookup di categorie/servizi/tag), che ritorna `gnType/lookup.LookUp`. |
| `mattermost.go` | Invio di notifiche/alert a un canale Mattermost via webhook (env `MATTERMOST_HOST`, `MATTERMOST_ALERT_WEBHOOK_KEY`). Usato per allarmi operativi, non per logica di dominio. |
| `milvus.go` | Client verso **Milvus** (vector DB), usato dai servizi che fanno ricerca semantica/embedding (es. ricerca full-text avanzata, raccomandazioni). |
| `shutdown.go` | Interfaccia `Closer` (`Close(ctx) error`) e `CloseGracefully`, pattern comune per lo spegnimento ordinato di server HTTP, pool DB, client Kafka/Milvus alla ricezione di `SIGINT`/`SIGTERM`. |
| `usecase_wrappers.go` | Middleware per gli usecase `swaggest/usecase` (es. `WarnDeprecated`, che logga un warning quando un endpoint deprecato viene invocato, usando reflection per risalire al nome del metodo). |

## Convenzioni per gli endpoint HTTP (`swaggest/usecase`)

Ogni `usecase.Interactor` registrato su `HttpService` segue queste regole:

- **Endpoint che restituiscono una risorsa** (`Get`, `Create`, `Update`, ricerche,
  liste): `output` è il DTO tipizzato del dominio (`models/v2/api/<dominio>DM`),
  popolato con `*output = res`.
- **Endpoint comando/azione** (nessuna risorsa da restituire: publish, delete,
  set-status, set-media, callback, ...): `output *commons.MessageOutput`
  (`models/v2/api/commons`), popolato al successo con
  `{ "message": "OK", "code": 200 }`. **Mai `output *struct{}`**: l'API Gateway
  KrakenD instrada questi endpoint con `output_encoding: json` e richiede *sempre*
  un oggetto JSON parsabile dal backend — un body vuoto produce un errore di
  parsing e un `500` senza corpo verso il client. Riferimento:
  `posts-data-manager-v2` → `UseCase.Delete()`.
- **Errori**: ritornare sempre `usecase.Error` con un `Value` avvolto e contestualizzato
  (`fmt.Errorf("contesto: %w", err)`) e uno `StatusCode` esplicito — mai l'errore nudo.
  Un helper locale (`internalError(msg, err)`) è il modo idiomatico per il caso 500.
- **Logging degli errori: centralizzato, non per-handler.** Ogni fallimento che
  arriva al client come `5xx` **deve** finire nello standard IO — il sistema di
  monitoring raccoglie i log dei container e ci costruisce gli alert. Lo si ottiene
  con un `usecase.Middleware` unico applicato a tutti gli interactor via
  `s.Service.Wrap(nethttp.UseCaseMiddlewares(...))` in `initServer`, che: (a) fa
  `recover()` sui `panic` (che non toccano il valore di ritorno e altrimenti
  verrebbero solo intercettati dal recoverer HTTP, con lo stack su stderr e nessuno
  `slog`), (b) logga con `slog.ErrorContext` gli errori che mappano su `5xx`
  (`rest.Err(err)` dà lo status effettivo) e con `slog.WarnContext` i `4xx`. Gli
  handler quindi NON loggano: si limitano a restituire `internalError(...)`. Così
  anche un handler nuovo che dimentica il wrap resta comunque tracciato.

**Takeaway per chi consuma `libs`**: è il layer da guardare per capire "come ci si
connette a Postgres/Kafka/S3/Milvus/SpiceDB in questo ecosistema", non "cosa
rappresenta un business/utente/ricetta".
