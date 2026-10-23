# ADR 0001 — SAVE vs SAVE-AND-PUBLISH: il consenso a pubblicare è un parametro di richiesta, non uno stato dell'entità

- **Stato**: Accettata — 2026-08-28
- **Ambito**: tutti i servizi DataManager (entità UGC con Preparazione interna)
- **Decisori**: team piattaforma Gnammus
- **Supersede**: —
- **Correlati**: ADR [0002](0002-preparazione-interna.md) (la macchina a stati
  su cui questo trigger si innesta);
  `skills/gnammus-go-ecosystem/reference/internal-preparation.md`;
  `recipes-data-manager-v2/doc-op/resync-app.md` (§10)

---

## Contesto

Ogni servizio DataManager porta un'entità da "appena creata" a "pubblicata"
attraverso la Preparazione interna (moderazione → traduzione → upload media →
promozione Core→Published → Published), con la macchina a stati condivisa:

```
draft → completed → in-preparation → ready-for-publishing → published
```

I servizi divergono su **come l'utente esprime la volontà di pubblicare**:

- **postsDM**: non c'è scelta. Ogni `Create`/`Update` che porta il contenuto a
  `completed` chiama subito `Publish()`. Un post nasce per essere pubblicato.
- **menusDM**: `Create`/`Update` accettano `publishAt` nel body. Se assente, il
  menu resta salvato (`draft`/`completed`) e non parte nulla; se presente, a
  contenuto completo parte `Publish()`. Esistono inoltre endpoint espliciti
  `POST …/publish` e `POST …/approve` per pubblicare un contenuto salvato in
  precedenza. Nessun dato "l'utente vuole pubblicare" viene persistito.
- **recipesDM** (porting Node→Go): persiste una colonna `requested_action`
  sull'entità (`approve`/`publish`), impostata da un endpoint dedicato
  (`POST /recipes/{uuid}/request/{action}`), e la macchina a stati locale
  (`RecipeFlow`) la rilegge ad ogni giro per decidere se avanzare. Un
  `Create`+`Update` "puliti" non pubblicano mai finché non arriva quella
  chiamata.

Il modello di recipesDM introduce stato mutabile e nascosto sull'entità
("l'utente ha chiesto di pubblicare"), separato dallo stato di avanzamento della
preparazione. Questo:

- duplica concettualmente il ruolo dello `status`;
- rende non idempotenti le transizioni (l'esito di `Update` dipende da un flag
  scritto da una chiamata precedente);
- richiede logica custom di reset del flag su ogni percorso di errore/rework;
- diverge da due servizi di riferimento che risolvono lo stesso problema senza
  persistere nulla.

La UI di prodotto chiede una distinzione esplicita fra **"Salva"** (bozza,
lavoro in corso) e **"Salva e pubblica"** / **"Pubblica"** (schedulazione
inclusa). Serve un contratto unico per tutti i DataManager.

## Decisione

**Il consenso a pubblicare è un input della singola richiesta, oppure una
chiamata esplicita e separata. Non è mai uno stato persistito sull'entità.**
L'entità persiste solo il proprio stato di avanzamento (`status`,
`publish_at`, `published_at`, `edited_at`).

### Contratto

1. **`publish_at` (o `publishAt`) opzionale** nel body di `Create` e `Update`
   di ogni DataManager. È il discriminante:

   | Body | Semantica | Effetto a contenuto completo (`!AnyMediaPending`) |
   |---|---|---|
   | senza `publish_at` | **SAVE** | moderazione/traduzione/processing media partono comunque; la `publish_at` già salvata resta invariata: senza una data salvata l'entità resta in `draft`/`completed` e **non viene pubblicata**, con una data salvata (programmazione precedente) la pubblicazione segue quella data |
   | `publish_at` = `null` | **SAVE e annulla programmazione** | la `publish_at` salvata viene azzerata; un'entità mai pubblicata resta in `draft`/`completed` e **non viene pubblicata** |
   | `publish_at` = ora o data passata | **SAVE AND PUBLISH** | parte `Publish()` → `in-preparation` → … → `published` |
   | `publish_at` = data futura | **SAVE AND SCHEDULE** | come sopra, ma la publish request scatta alla data |

2. **Endpoint esplicito `POST /<entità>/{uuid}/publish`** (`publish_at`
   opzionale nel body) per pubblicare un'entità salvata in precedenza come
   bozza, senza rieditarla. Un servizio può aggiungere `POST
   /<entità>/{uuid}/approve` se il dominio richiede un passo di approvazione
   distinto dalla pubblicazione; se non serve, `publish` basta.

3. **`Publish(ctx, uuid, publishAt)`** è un metodo di servizio dedicato,
   idempotente, con `switch` per-stato (riferimento: `postsDM`/`menusDM`
   `Publish`):
   - default `publishAt = now` se assente;
   - guardia prima-pubblicazione: se `!published_at.IsSet() &&
     Core.AnyBlockingContent()` → no-op con warning (non si manda in
     preparazione contenuto bloccante mai pubblicato);
   - `draft` mai pubblicato → errore; `draft` già pubblicato → `in-preparation`
     + `sendToPrepare`; `completed` → `in-preparation` + `sendToPrepare`;
     `in-preparation` → errore; `ready-for-publishing` → registra la publish
     request.

4. **EDIT di un'entità già pubblicata**: `Update` chiama `Publish(now)` a
   contenuto completo — le modifiche vanno live appena conclusa la preparazione.
   Un `publish_at` futuro **non** si applica agli update di un'entità già
   pubblicata (la ripubblicazione posticipata di contenuto già live non è un
   caso d'uso supportato).

5. **Nessuno stato di "intenzione di pubblicare" viene persistito.** Un
   servizio che oggi ha una colonna equivalente (`requested_action`) la
   dismette come gate del flow; può mantenerla in sola lettura per
   compatibilità durante la finestra di migrazione, ma la macchina a stati non
   la consulta.

6. **Coda di pubblicazione**: apertura di un nuovo ciclo di preparazione
   (`sendToPrepare`) e `Update`/`Delete` rimuovono prima le publish request
   pendenti dell'entità (puntano alla versione precedente). La publish request
   corretta viene ricreata da `SetStatus("ready-for-publishing")` a
   preparazione conclusa, con il `publish_at` aggiornato.

## Alternative considerate

- **Modello postsDM puro (pubblica sempre)** — scartato: post e reel nascono
  per essere pubblicati, ma ricette, menu e altre entità hanno un ciclo di
  editoria in cui la bozza è uno stato di prima classe. Forzare la
  pubblicazione ad ogni completamento non è accettabile per il dominio.
- **Flag booleano `publish: true|false` nel body** — scartato in favore di
  `publish_at`: un solo campo copre SAVE, SAVE-AND-PUBLISH e SAVE-AND-SCHEDULE;
  un booleano richiederebbe comunque un secondo campo per la data.
- **Mantenere `requested_action` persistito (status quo recipesDM)** —
  scartato: introduce stato mutabile ridondante, transizioni non idempotenti e
  diverge dai servizi di riferimento senza un beneficio di dominio.
- **Solo endpoint `/publish`, nessun `publish_at` in create/update** —
  scartato: raddoppia le chiamate FE per il caso comune "crea e pubblica" e
  non copre bene lo scheduling contestuale alla stesura.

## Conseguenze

### Positive
- Contratto unico e prevedibile su tutti i DataManager (posts, menu, ricette e
  futuri).
- Transizioni idempotenti: l'esito di `Update` dipende dal body corrente e
  dallo stato di avanzamento persistito (`status`, `publish_at`, `published_at`),
  non da un flag di intenzione scritto da chiamate precedenti. Una `publish_at`
  salvata è una data di pubblicazione già decisa: un SAVE senza `publish_at` la
  rispetta, un `publish_at: null` la annulla.
- Meno stato mutabile sull'entità, meno logica di reset sui percorsi di
  errore/rework.
- La UI "Salva" / "Salva e pubblica" / "Pianifica" mappa 1:1 sul contratto.

### Negative / costi
- **Cambio di contratto FE** per i servizi che oggi divergono (recipesDM): il
  client deve smettere di chiamare l'endpoint `request/{action}` e passare
  `publish_at` su create/update o chiamare `/publish`. Richiede coordinamento
  con webapp (Flutter/Next.js) e una finestra di compatibilità.
- Ogni DataManager deve esporre `POST /<entità>/{uuid}/publish` e implementare
  `Publish()` con la stessa forma — lavoro di allineamento sui servizi non
  ancora conformi.
- La semantica "publish_at futuro ignorato sugli update di entità già
  pubblicate" va documentata chiaramente lato API per evitare aspettative
  sbagliate.

## Conformità

| Servizio | Stato | Note |
|---|---|---|
| postsDM | conforme (caso degenere) | pubblica sempre; nessun `publish_at` opzionale perché non ha il caso "bozza". Se in futuro servisse SAVE, adotta il contratto pieno. |
| menusDM | **conforme, implementazione di riferimento** | `publishAt` in create/update + `/publish` + `/approve`; nessuno stato di intenzione persistito. |
| recipesDM | **conforme** (2026-10-05) | `publishAt` (date-time o `null`) nel body di `POST /recipes` e `PUT /recipes/{uuid}`: assente lascia invariata la data salvata (come menusDM), `null` la azzera, una data pubblica o programma. Un update con solo `publishAt` cambia la data senza ripreparare il contenuto. `POST /recipes/{uuid}/publish` con `publish_at` opzionale. `requested_action` resta in tabella ma la macchina a stati non la legge; `POST /recipes/{uuid}/request/{action}` (legacy) chiama `Publish`. Divergenza aperta: `/publish` legge ancora `publish_at` (snake case), usato da app e webapp. |
| altri DataManager futuri | devono nascere conformi | — |

## Riferimenti

- ADR [0002](0002-preparazione-interna.md) — Preparazione interna: macchina a
  stati e pattern condiviso su cui questo trigger si innesta.
- `skills/gnammus-go-ecosystem/reference/internal-preparation.md` — guida
  implementativa della Preparazione interna.
- `business-data-manager/services/menusService/service.go` — `Create`,
  `Update`, `Publish`, `Approve`, `SetStatus` (implementazione di riferimento).
- `posts-data-manager-v2/services/service.go` — `Publish`, `SetStatus`.
- `recipes-data-manager-v2/doc-op/resync-app.md` — §10 (analisi menu + delibera
  D1), Fasi 2–3.
