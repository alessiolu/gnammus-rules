# Outbox transazionale — quando usarlo e come adottarlo

Decisione di piattaforma: ADR [0004](../../../adr/0004-outbox-transazionale.md).
Uso del pacchetto (API, garanzie, configurazione, osservabilità):
`libs/v2/outbox/README.it.md`. Qui: quando serve, la checklist per adottarlo in un
servizio e gli errori da evitare. Implementazione di riferimento:
business-data-manager (claim, rollback del claim, cancellazione dei business).

## Quando serve

Serve quando un'operazione **scrive sul DB del servizio e informa altri servizi**
(messaggi Kafka, relazioni SpiceDB) e uno stato a metà resterebbe incoerente senza
che nessuno lo ripari: DB aggiornato e messaggio perso, o messaggio partito e DB
annullato. Il segnale tipico è una compensazione (`revert…`) dopo un invio fallito.

Non serve quando:

- il messaggio non dipende da una scrittura sul DB dello stesso servizio;
- perdere il messaggio è innocuo o qualcun altro lo ripara (ricostruzione
  periodica, sentry di consistenza);
- il produttore è già ripetibile da solo (un consumer Kafka che rielabora);
- è un messaggio della Preparazione interna (`libs/v2/preparable`): resta fuori
  finché non si rivede quel pacchetto.

Si adotta **flusso per flusso, un servizio alla volta**, in un compito dedicato.

## Checklist di adozione

1. **Migration** in migration-manager: tabella `<servizio>_outbox` con lo schema di
   `libs/v2/outbox/testdata/schema.sql` (due indici parziali su `sent_at IS NULL`).
   Va applicata **prima** del deploy del servizio.
2. **Unità di lavoro**: i repository coinvolti accettano `libs.DBTX` e si legano
   alla transazione (`WithTx`); un `Runner.Do(ctx, func(ctx, tx) error)` apre la
   transazione, passa i repository e una funzione `Enqueue`, fa commit o rollback.
   Riferimento: `repositories/uow` del business DM.
3. **Scrittura dei messaggi**: nel flusso, dentro la transazione, `outbox.FromMessager`
   sui messaggi `models/v2/messages` già esistenti e `Enqueue` **dopo** le scritture
   di dominio che prendono il lock sulla riga dell'entità (`SELECT … FOR UPDATE`,
   `UPDATE`). Togliere la produzione diretta e le compensazioni del flusso.
4. **Chiavi**: scegliere la `Key` in base a cosa deve restare in ordine (di solito
   l'uuid dell'entità). Due messaggi che devono restare in ordine tra loro devono
   avere la stessa chiave anche se riguardano entità diverse.
5. **SpiceDB**: `spicedb.Upsert` / `spicedb.RemoveAll` invece delle chiamate dirette
   ad `auth`, con lo stesso handler per tutti i servizi (`spicedb.Handler`).
6. **Relay**: `ConfigFromEnv` (errore = il servizio non parte), `NewRelay` con gli
   handler dei `Kind` usati, `Start(ctx)`, e il relay negli input di
   `libs.CloseGracefully` (si chiude prima del producer Kafka e del pool).
7. **Configurazione**: le variabili `OUTBOX_*` nei job Nomad (`cicd/job-*.hcl`).
8. **Osservabilità**: rotta interna con `GetStats` (non nell'health check), avviso
   sui log `outbox stats` a livello ERROR, playbook di sblocco nel `doc-op` del
   servizio.
9. **Messaggi identici**: test golden che confronta topic, chiave, valore e header
   dei messaggi prima e dopo l'adozione (riferimento:
   `services/businessService/outbox_messages_test.go` del business DM).
10. **Consumer idempotenti**: per ogni messaggio del flusso, verificare che ogni
    consumer dia lo stesso stato con una consegna doppia e con messaggi di altre
    chiavi arrivati in un ordine diverso; se non lo è, correggerlo prima del
    rilascio. Prova su docker-dev rimettendo in coda le righe
    (`UPDATE … SET sent_at = NULL, next_attempt_at = now()`).
11. **Test**: transazione che fallisce a ogni passo → nessuna riga; test
    d'integrazione su Postgres reale con lo schema del servizio.

## Errori da evitare

- Produrre lo stesso messaggio sia dall'outbox sia direttamente.
- Chiamare `Enqueue` prima delle scritture di dominio: l'ordine per chiave può non
  seguire quello dei commit.
- Validare i dati nell'handler invece che prima di `Enqueue`: una riga non valida
  resta bloccata e ferma le successive con la stessa chiave.
- Scartare una riga bloccata senza verificare lo stato dei destinatari (vedi
  "Sblocco manuale" nel README).
- Dare per scontato l'ordine tra chiavi diverse (per esempio `entity-deleting`,
  con chiave `business`, rispetto ai messaggi con chiave l'uuid dell'entità).
- Leggere gli header Kafka per posizione: l'outbox li ordina per nome e aggiunge
  `outboxUuid`.
- Mettere le statistiche dell'outbox nell'health check: righe bloccate non si
  risolvono riavviando il servizio.
