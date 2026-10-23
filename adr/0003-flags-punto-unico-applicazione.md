# ADR 0003 — Flags dei contenuti: punto unico di applicazione, dichiarazione utente e relation ACL indipendenti

- **Stato**: Accettata — 2026-10-14
- **Ambito**: tutti i servizi DataManager che hanno, o avranno, la colonna `flags`
  (oggi: recipes, posts, business, products, menus)
- **Decisori**: team piattaforma Gnammus, team ACL
- **Supersede**: —
- **Correlati**: ADR [0002](0002-preparazione-interna.md) (la transizione a
  `published` da cui oggi parte la scrittura dei flags);
  `recipes-data-manager-v2/doc-op/issues/007-flags-dichiarati-utente.md`
  (analisi, decisioni D1–D22, piano);
  `content-moderation-service/doc-op/scoring/flags.md` (scoring dei flags)

---

## Contesto

La colonna `flags` (`jsonb`) di un'entità contiene, per ogni flag, i punteggi
delle fonti che lo hanno rilevato e un valore aggregato `global`. Oggi esiste un
solo flag (`alcohol`) e una sola fonte: la moderazione. Il valore è scritto solo
nella transizione a `published`, sostituendo l'intera colonna con l'esito di
`Editing.PublishableFlags()`. Nessun servizio la legge.

Cambiano tre cose:

1. **Dichiarazione dell'utente.** L'utente può dichiarare un flag da una
   checkbox del client. La dichiarazione deve valere subito, anche
   sull'entità già pubblicata, e non deve essere sovrascritta dalla
   moderazione.
2. **ACL dai flags.** `global` determina una relation SpiceDB (`flag` →
   `content_flag`) che restringe il permesso `view`.
3. **Nuovi flags.** Dopo `alcohol` arriveranno almeno `promoted` e `medical`,
   e i flags potranno essere presenti su tutte le entità.

Una PATCH con la sola checkbox non contiene UGC: non avvia la Preparazione
interna né una nuova pubblicazione. Se la scrittura dei flags e le sue
conseguenze restassero nel ramo `published`, la dichiarazione non avrebbe
effetto fino alla prossima pubblicazione.

## Decisione

### Punto unico di applicazione

In ogni DataManager la colonna `flags` è scritta da **una sola funzione**, che
centralizza tutti i trigger di azione derivati dai flags. La funzione:

1. riceve un **modificatore di dominio**;
2. blocca la riga dell'entità (`SELECT … FOR UPDATE`);
3. applica il modificatore e ricalcola `global`;
4. persiste la colonna in **merge-patch** (`jsonb:"patch"`, espressione
   null-safe di `PrepareJsonPatch`);
5. rilegge lo stato salvato ed esegue le reazioni.

I chiamanti sono due:

| Chiamante | Modificatore | Slot toccati |
|---|---|---|
| Transizione a `published`, a valle della moderazione | di sistema | solo gli slot dei provider; mette a `Unset` quelli non più presenti nell'esito |
| Create / Update dell'utente con il campo `flags` | utente | solo `ugc` |

La PATCH con la sola checkbox segue un percorso dedicato: nessun reset delle
fonti, nessuna nuova moderazione, nessun cambio di stato. Se la richiesta
contiene anche UGC, il modificatore utente si applica subito e la Preparazione
interna richiamerà la funzione con il modificatore di sistema.

### Modello dei flags

- Ogni flag è un insieme di **slot**, uno per fonte (`google`, `azure`, …,
  `ugc`), più `global`.
- `global` è il **massimo degli slot valorizzati**, `ugc` incluso, calcolato da
  un'unica funzione condivisa in `models/v2/gnType`.
- Lo slot `ugc` vive in un **tipo dedicato ai flags**, distinto da
  `gnType.Scores` (usato anche per i punteggi delle categorie di moderazione).
- **Elenco unico in `models`.** I flags sono una decisione di sistema, non del
  singolo DataManager: l'elenco è `gnType.FlagSet` (`models/v2/gnType/flags.go`),
  una struct con un campo per flag. La stessa struct definisce l'esito di
  moderazione (`ModerationFlags`), la colonna dell'entità (`ContentFlags`) e la
  dichiarazione dell'utente (`FlagsDeclaration`). Elenco iniziale: `alcohol`,
  `promoted`, `medical`.
- **Nessuna bonifica all'aggiunta di un flag.** Aggiungere un flag significa
  aggiungere un campo a `FlagSet`. Un flag assente da un documento esistente è
  letto come "non valorizzato" (`Ignore`): nessun `global`, nessuna relation.
  La prima scrittura che lo riguarda (moderazione o dichiarazione) crea il nodo
  via merge-patch. Un flag che resta senza slot viene rimosso dal documento, non
  azzerato.

Esempio: moderazione 0.8, dichiarazione utente presente.

```json
"alcohol": { "global": 1, "google": 0.8, "azure": 0.3, "ugc": 1 }
```

Rimuovendo la dichiarazione, `ugc` sparisce e `global` torna 0.8.

### Contratto di input

Campo top-level nel body di Create e Update, fuori dall'editing:

```json
"flags": { "alcohol": { "ugc": 1 } }
```

- `{"<flag>": {"ugc": 1}}` → dichiara il flag.
- `{"<flag>": {"ugc": null}}` → rimuove la dichiarazione.
- Campo assente → nessun effetto.
- Rifiutati con 400: `ugc` diverso da `1` (in particolare `0`: la dichiarazione
  è solo al rialzo), `"flags": null`, `{"<flag>": null}`, slot diversi da `ugc`,
  nomi di flag inesistenti.

Tutti i flags esistenti sono dichiarabili dall'utente.

Nessun valore in input può toccare gli slot scritti dalla moderazione.

Possono dichiarare o rimuovere un flag solo **owner ed editor**, con lo stesso
controllo dell'update dell'entità.

### Lettura

*Rivista il 2026-10-15.*

- **Risposte "for update"** (get-for-update, create, update, copy): `flags`
  mantiene la struttura completa della colonna (`ContentFlags`: slot e
  `global` per ogni flag).
- **Tutte le altre GET** (viste base/feed/full, bulk, guests e le viste di
  entità annidate in altri contenuti): `flags` espone solo `promoted`, sempre
  presente:

  ```json
  "flags": { "promoted": true }
  ```

  `promoted` è `true` se `flags.promoted.global > 0.7` (strettamente
  maggiore), `false` altrimenti, flag assente compreso. La regola vive in un
  solo punto condiviso: `ContentFlags.ToHydrated()` e la soglia
  `gnType.PromotedThreshold` (`models/v2/gnType/flags.go`).
- **Punto di idratazione: liveHydrator.** Le viste in lettura implementano
  `interfaces.HydratableFlags` (`GetContentFlags` / `SetFlags`): portano la
  colonna letta in un campo non serializzato e il passo `hydrateFlags` di
  `LiveHydrator.Hydrate` valorizza `flags` con la forma ridotta. Il DataManager
  non costruisce il nodo a mano.
- **Vista guest riservata** (*aggiunta il 2026-10-22*). Un guest non è un
  utente SpiceDB, quindi la relation `flag` non lo raggiunge. Se i flags
  dell'entità producono una relation `flag`, l'endpoint `/guests/*` risponde
  200 con `"restricted": "alcohol"` e i soli campi di identità (`uuid`,
  `owner`, `flags` e il titolo dell'entità), senza contenuto. La regola è
  `flags_reactor.Restricts` (`libs/v2/flags_reactor`), che riusa la stessa
  valutazione del reactor: il guest è trattato come un utente in `restricted`
  per ogni `content_flag` (`alcohol` e `alcohol_promoted`). Oggi: post, reel e ricette; menu e prodotti quando
  il reactor arriva in business-data-manager.

### Copia

La copia di un'entità (es. `Copy` di una ricetta) non porta alcun flag: la
dichiarazione resta un atto esplicito dell'utente sulla nuova entità.

### Relation ACL dei flags

- Le relation SpiceDB derivate dai flags sono **indipendenti** dal set ACL
  ricostruito dai nodi `Acl` di editing e published.
- `UpsertRelations` non agisce mai sulle relation dei flags.
- Le relation dei flags sono scritte con `WriteRelationshipUpdates`
  (`libs/v2/auth`) dentro la reazione chiamata dalla funzione unica.
- La relation è allineata a `global` **a ogni chiamata**, qualunque sia lo
  stato dell'entità (bozza inclusa). La reazione è idempotente.
- Ordine: prima il DB, poi SpiceDB. Un errore SpiceDB è loggato e restituito;
  una nuova chiamata riallinea partendo dallo stato salvato.
- **Monotonia.** Per ogni flag, un `global` più alto produce un effetto
  uguale o più restrittivo, mai un privilegio. Con la dichiarazione solo al
  rialzo e gli slot della moderazione non modificabili, l'utente può soltanto
  restringere il proprio contenuto: `global` non scende mai sotto il valore
  della moderazione. Un flag il cui effetto non è monotono non può essere
  dichiarabile e richiede un nuovo ADR.
- La soglia di `global` che attiva la relation e la logica "flags → relation"
  stanno in un modulo condiviso (`models` o `libs`), non nei singoli servizi.

### Ripartizione

- Funzione unica, modificatori, tipo dei flags, contratto di input e firma
  dell'aggancio verso la reazione: team piattaforma.
- Implementazione della reazione, soglia, esclusione delle relation dei flags
  da `UpsertRelations`: team ACL.

## Alternative considerate

- **Flags scritti solo alla pubblicazione** (stato attuale). Scartata: una
  dichiarazione senza UGC non avrebbe effetto fino alla pubblicazione
  successiva.
- **Endpoint utente che scrive la colonna direttamente.** Scartata: due
  scrittori con logiche diverse, e le reazioni ACL andrebbero duplicate.
- **Relation dei flags gestite insieme all'ACL di visibilità.** Scartata: un
  cambio di flag rieseguirebbe l'ACL dall'editing, rendendo effettivo in
  anticipo un cambio di visibilità non ancora pubblicato; e `UpsertRelations`
  cancellerebbe la relation a ogni pubblicazione.
- **Booleano in input tradotto dal server.** Scartata: in contrasto con la
  regola "solo float" sui flags.
- **`flags: null` come rimozione bulk delle dichiarazioni.** Scartata: in
  merge-patch `null` su un nodo significa "cancella il nodo", e una rimozione
  bulk toglierebbe anche dichiarazioni su flags che il client non mostra.
- **Slot `ugc` in `gnType.Scores`.** Scartata: comparirebbe anche nei punteggi
  delle categorie di moderazione, dove non ha significato.

## Conseguenze

### Positive

- Un solo punto in cui i flags cambiano e in cui partono le reazioni:
  pubblicazione e dichiarazione utente producono lo stesso risultato.
- La dichiarazione ha effetto immediato senza toccare la Preparazione interna.
- Nuovi flags e nuove entità si aggiungono senza nuove varianti locali.

### Negative / costi

- Il passaggio della colonna `flags` a merge-patch e il modificatore di sistema
  devono uscire **insieme** all'endpoint di dichiarazione, in ogni servizio:
  altrimenti la prima ripubblicazione (replace completo) cancella `ugc`.
- DB e SpiceDB non sono atomici: la consistenza si basa sull'idempotenza e sul
  nuovo tentativo.
- Lock di riga in più nella transizione a `published`.

## Conformità

Un DataManager è conforme se:

- la colonna `flags` è scritta solo dalla funzione unica, ed è `jsonb:"patch"`;
- la transizione a `published` e il Create/Update dell'utente chiamano quella
  funzione, con il proprio modificatore;
- il percorso "solo flags" dell'Update non cambia stato e non avvia la
  Preparazione interna;
- le risposte "for update" espongono `ContentFlags`; tutte le altre GET
  espongono solo `{"promoted": bool}`, idratato dal liveHydrator
  (`HydratableFlags`);
- nessuna chiamata a `UpsertRelations` include o rimuove le relation dei flags.

Servizio pilota: recipesDM v2. Replica successiva su postsDM v2 e
business-data-manager (business, products, menus).

## Riferimenti

- `recipes-data-manager-v2/doc-op/issues/007-flags-dichiarati-utente.md`
- `recipes-data-manager-v2/doc-op/issues/007-flags-dichiarati-utente/vincoli-acl.md`
- `models/v2/gnType/moderation.go` (`ModerationFlags`, `MaxByGlobal`)
- `libs/v2/auth/spicedb.go` (`UpsertRelations`, `WriteRelationshipUpdates`)
- acl-service, commit `d3b7335` (`relation flag: content_flag`)
