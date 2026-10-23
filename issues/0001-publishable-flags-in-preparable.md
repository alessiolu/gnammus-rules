# Issue 0001 — Valutare `PublishableFlags` nell'interfaccia `Preparable`

- **Stato**: Rinviata — 2026-09-28
- **Ambito**: tutti i servizi DataManager (entità UGC con Preparazione interna)
- **Correlati**: ADR [0002](../adr/0002-preparazione-interna.md);
  `libs/v2/preparable/preparable.go` (TODO "make getText and getMedia methods");
  implementazione di riferimento in postsDM (`SetStatus("published")`)

---

## Contesto

I flags di moderazione (`gnType.ModerationValue.Flags`, oggi solo `alcohol`)
vengono aggregati e scritti nella colonna `flags jsonb` al momento della
pubblicazione. I nodi flags arriveranno su tutte le entità UGC (recipes,
business, products, stores, groups, menus, …).

La logica è già condivisa in `models/v2/gnType`:

- `gnType.PublishableFlags(texts map[string]*TextSource, medias map[string]*MediaSource)`
- `TextSource` / `MediaSource` / `PosterSource`: `.PublishableFlags()` e `.IsPublishable()`
- `ModerationFlags.MaxByGlobal`

Ogni DataManager aggiunge solo un wrapper di una riga sul proprio modificatore
di dominio:

```go
func (e *Editing) PublishableFlags() gnType.ModerationFlags {
	return gnType.PublishableFlags(e.GetTextFields(), e.GetMediaFields())
}
```

**Decisione attuale: `PublishableFlags` NON viene aggiunto all'interfaccia
`libs/v2/preparable.Preparable`.**

## Vantaggi dell'inserimento in `Preparable`

1. **Obbligo verificato dal compilatore.** Ogni DataManager che usa
   `preparable` dovrebbe implementarlo, altrimenti non compila: nessuna entità
   potrebbe dimenticarsi i flags.
2. **Calcolo in un punto comune.** Se `libs/v2/preparable` o `content_preparer`
   avessero un passo di pubblicazione condiviso, potrebbero calcolare i flags per
   tutte le entità allo stesso modo.
3. **Contratto esplicito.** Chi fa onboarding di un nuovo DataManager troverebbe
   i flags tra i requisiti della Preparazione interna.

## Perché oggi non conviene

- **Nessuno chiamerebbe il metodo.** `preparable` gestisce moderazione,
  traduzione e media, non la pubblicazione: la pubblicazione
  (`SetStatus("published")`) è codice di ogni singolo servizio. In Go
  un'interfaccia si definisce dove viene usata; un metodo che nessuno chiama
  tramite l'interfaccia aggiunge un obbligo e nessuna funzionalità.
- **La logica è già condivisa** in `gnType`. Per ogni entità resta un wrapper di
  una riga, e l'interfaccia non lo eliminerebbe.
- **Il costo cade tutto insieme.** Al primo aggiornamento di `libs`, ogni
  DataManager smetterebbe di compilare finché non implementa il metodo, anche
  quelli che non usano ancora i flags.

## Quando rivalutare

Insieme al refactor già annotato in `libs/v2/preparable/preparable.go` ("make
getText and getMedia methods"). Se `Preparable` esponesse `GetTextFields()` /
`GetMediaFields()`, `preparable` potrebbe calcolare i flags da sé con:

```go
gnType.PublishableFlags(entity.GetTextFields(), entity.GetMediaFields())
```

Così sparirebbe anche il wrapper per entità, senza aggiungere un metodo
all'interfaccia. Ha senso insieme a un passo di pubblicazione condiviso nella
libreria.
