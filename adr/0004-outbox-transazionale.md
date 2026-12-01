# ADR 0004 — Outbox transazionale per i messaggi legati a una scrittura sul DB

- **Stato**: Accettata — 2026-12-01
- **Ambito**: i servizi Go che, nella stessa operazione, cambiano il proprio
  stato e informano altri servizi (Kafka/RedPanda, SpiceDB). Primo adottante:
  business-data-manager (claim e rollback del claim, cancellazione dei business)
- **Decisori**: team piattaforma Gnammus
- **Supersede**: —
- **Correlati**: ADR [0002](0002-preparazione-interna.md) (i messaggi della
  Preparazione interna restano fuori, vedi "Ambito dell'adozione");
  `discovery/search/doc-op/tasks/around-me/11-outbox.md` (analisi, decisioni,
  esiti di OBX-1…OBX-11); `libs/v2/outbox/README.it.md` (uso del pacchetto)

---

## Contesto

Un'operazione come il claim di un placeholder scrive più tabelle del business
DM e deve poi informare quattro destinazioni: SpiceDB (relazioni del nuovo
business), geo (`poi-ingestion`), search (`search-ingestion`) e lo stesso DM
(`claim-update`). Prima di questa decisione i messaggi partivano dopo il commit,
uno alla volta, e un errore a metà avviava una compensazione (`revertClaim`) che
a sua volta poteva fallire:

- DB aggiornato e messaggio perso: geo o search restano sullo stato precedente,
  senza che nessuno se ne accorga;
- messaggio partito e DB annullato: gli altri servizi vedono un business che
  non esiste;
- compensazioni non atomiche: un claim fallito a metà poteva lasciare il
  placeholder rivendicato e senza business (C1–C4, C10 dell'analisi del claim).

Lo stesso problema riguarda ogni operazione che scrive sul DB e informa altri
servizi; il rollback del claim e le menzioni lo hanno reso più frequente.

## Decisione

### Outbox transazionale

I messaggi si scrivono come righe di una tabella outbox **nella stessa
transazione** delle scritture di dominio. Un relay, nel processo del servizio,
legge le righe non ancora inviate e le consegna. Se la transazione fallisce non
parte niente; se riesce, ogni messaggio arriva almeno una volta. Le
compensazioni scompaiono.

### Una tabella per servizio

Ogni servizio ha la sua tabella `<servizio>_outbox`, creata da
migration-manager prima del deploy. Il DB è condiviso, ma la tabella resta del
servizio: proprietà chiara, nessuna contesa di lock fra servizi.

### Relay nel processo, una replica attiva

Il relay gira in ogni replica; lavora solo quella che ottiene il lock consultivo
di sessione della tabella. Le altre riprovano a intervalli e subentrano se la
connessione della replica attiva cade. Nessun servizio nuovo da gestire.

### Ordine per chiave, consegna almeno una volta

- I messaggi con la stessa chiave arrivano nell'ordine di scrittura; una riga
  che fallisce blocca solo le successive con la stessa chiave.
- Nessun ordine tra chiavi diverse: chi produce sceglie la chiave in base a
  cosa deve restare in ordine (di solito l'uuid dell'entità).
- La consegna è almeno una volta: **ogni consumer di un messaggio che passa
  dall'outbox deve essere idempotente**, anche rispetto a messaggi di altre
  chiavi arrivati in un ordine diverso.
- Una riga non si scarta mai in automatico: si ripete con attesa crescente
  finché la causa non è corretta.

### Messaggi identici

I messaggi Kafka consegnati dall'outbox hanno lo stesso topic, la stessa
chiave, lo stesso valore e gli stessi header di quelli prodotti direttamente,
più l'header `outboxUuid`. Adottare l'outbox non cambia il contratto con i
consumer.

### Pacchetto in `libs`

Il meccanismo sta in `libs/v2/outbox` (scrittura delle righe, relay, handler
Kafka, statistiche). Le scritture SpiceDB hanno un handler comune in
`libs/v2/outbox/spicedb`, separato per non portare le dipendenze authzed a chi
usa solo Kafka. Il pacchetto è solo additivo: i servizi che non lo usano non
cambiano comportamento.

### Ambito dell'adozione

L'outbox si adotta flusso per flusso, un servizio alla volta, dove uno stato a
metà resterebbe incoerente senza che nessuno lo ripari. Non serve per messaggi
non legati a una scrittura sul DB, per messaggi la cui perdita è innocua o
riparata altrove, né per produttori già ripetibili (consumer Kafka). I messaggi
della Preparazione interna (`libs/v2/preparable`) restano fuori finché non si
rivede quel pacchetto.

## Alternative considerate

- **Messaggi dopo il commit con compensazione** (stato precedente). Scartata:
  la compensazione può fallire a sua volta e non copre il crash del processo tra
  commit e invio.
- **Change data capture (Debezium o replica logica).** Scartata: infrastruttura
  nuova da gestire in tutti gli ambienti, e i messaggi si ricavano dalle righe
  invece di essere scritti in modo esplicito dal dominio.
- **Una tabella outbox condivisa fra servizi.** Scartata: proprietà confusa,
  un relay o un lock per tutti, una riga bloccata di un servizio che può
  rallentare gli altri.
- **Relay come servizio separato.** Scartata per ora: un deploy in più senza un
  vantaggio concreto con un solo adottante; il pacchetto lo permette in futuro.

## Conseguenze

### Positive

- Nessuno stato a metà tra DB e messaggi; meno codice di compensazione.
- Un messaggio che non si riesce a consegnare resta visibile (righe in attesa,
  log, statistiche) invece di perdersi.
- Le adozioni successive riusano lo stesso pacchetto e lo stesso handler
  SpiceDB.

### Negative / costi

- L'idempotenza dei consumer diventa un obbligo verificato per ogni flusso.
- Una riga bloccata ferma le righe successive con la stessa chiave: serve un
  presidio (log `outbox stats` a livello ERROR, rotta interna delle statistiche,
  playbook di sblocco).
- Gnammus non ha metriche Prometheus: l'osservabilità è nei log JSON e in
  `GetStats`.
- La consegna non è immediata: dopo il commit passa dal relay (millisecondi con
  `NOTIFY`).

## Conformità

Un servizio che adotta l'outbox è conforme se:

- ha la sua tabella `<servizio>_outbox` (schema del pacchetto), creata prima
  del deploy;
- scrive i messaggi del flusso con `outbox.Enqueue` nella transazione delle
  scritture di dominio, **dopo** le scritture che prendono il lock sulla riga
  dell'entità, e non li produce anche direttamente;
- avvia il relay tra gli input dello spegnimento ordinato e configura le
  variabili `OUTBOX_*` nei job;
- espone le statistiche su una rotta interna e ha un playbook di sblocco;
- dimostra che i messaggi sono identici a quelli prodotti prima (test golden) e
  che i consumer sono idempotenti con la consegna doppia.

## Riferimenti

- `libs/v2/outbox/README.it.md`, `README.md` (uso, garanzie, configurazione)
- skill `gnammus-go-ecosystem`, `reference/outbox.md` (checklist di adozione)
- `discovery/search/doc-op/tasks/around-me/11-outbox.md` (analisi ed esiti)
- `data-managers/businesses/doc-op/playbook-outbox.md` (playbook operativo)
- business-data-manager, `services/businessService/outbox_messages_test.go`
  (golden test dei messaggi)
