# 01 — Issue Types e Template

Come sono organizzati i tipi di issue nell'organizzazione `AgicCompany` e come funzionano i
template (Issue Form) condivisi.

## Issue Types (tipi di work item)

Definiti a livello di **organizzazione** in *Settings → Issue Types*. Sono condivisi da tutte le repo:

| Tipo | Scopo |
|------|-------|
| **Epic** | Obiettivo di business strategico (raggruppa Feature) |
| **Feature** | Blocco di valore, si scompone in User Story |
| **User story** | Requisito dal punto di vista utente, con acceptance criteria |
| **Task** | Attivita tecnica/operativa tracciabile |
| **Bug** | Difetto con repro steps e triage |
| **Impediment** | Ostacolo che blocca il team |
| **Spike** | Indagine time-boxed per ridurre incertezza |

Il tipo si imposta sull'issue (sidebar destra, campo **Type**) oppure automaticamente scegliendo
il template corrispondente.

## Issue Template (Issue Form)

I template vivono nella repo speciale **`AgicCompany/.github`**, in `.github/ISSUE_TEMPLATE/`.
Sono **Issue Form** in formato `.yml`: form guidati con campi obbligatori, dropdown e placeholder.

Un template per tipo:

| File | Tipo | Campi obbligatori |
|------|------|-------------------|
| `1-epic.yml` | Epic | Visione, Valore atteso |
| `2-feature.yml` | Feature | Obiettivo, Valore di business |
| `3-user-story.yml` | User story | Description, Acceptance criteria |
| `4-task.yml` | Task | Descrizione attivita |
| `5-bug.yml` | Bug | Repro steps, Current, Expected |
| `6-impediment.yml` | Impediment | Descrizione, Azioni |
| `7-spike.yml` | Spike | Obiettivo, Domande, Timebox |

Ogni form imposta automaticamente il **Type** tramite la chiave `type:` nel front-matter.

### Versione semplificata dei template (approccio leggero)

Oltre ai 7 template completi esiste un set **semplificato** nella cartella
`.github/simplified-issue-templates/` (dentro `.github` ma **fuori** da `ISSUE_TEMPLATE/`), con gli
stessi tipi ma solo i campi essenziali. Serve ai progetti che vogliono un approccio più snello.

Punti chiave:

- La cartella è **fuori** da `.github/ISSUE_TEMPLATE/`: GitHub non la interpreta come set di
  template dell'org, quindi **non compare nel selettore** e non interferisce con l'anteprima dei
  template completi. I progetti standard dell'org continuano a vedere **solo i 7 completi**
  (nessun clutter, niente "14 tipi").
- Il set semplificato usa gli **stessi `type:`** dei completi: cambia solo il numero di campi del
  form, non la classificazione dell'issue.
- **Per attivarlo in un progetto**: copiare i file `.yml` da `simplified-issue-templates/` nella
  root `.github/ISSUE_TEMPLATE/` del **repo di progetto**. Quel repo mostrerà solo i template
  semplificati, perché la cartella locale **sovrascrive** i default dell'org (override
  tutto-o-niente).

Istruzioni operative complete: vedi il [README della cartella semplificata](../.github/simplified-issue-templates/README.md).

### Regola di propagazione (importante)

- I template della repo `.github` valgono come **default per TUTTE le repo dell'org**.
- ⚠️ La repo `.github` **deve essere `public`**: i default non vengono ereditati se e private/internal.
- Se una repo ha una **propria** cartella `.github/ISSUE_TEMPLATE/`, quella **sostituisce** i default.

## Campi org-level vs campi nel form

Alcuni attributi NON stanno nei form perche esistono come **Issue Field org-level** (sidebar issue):
Priority, Severity, Effort level, Start date, Target date, **Effort (numeric)**, Detected in production,
Bug categorization, ecc. Questo evita duplicazioni e li rende utilizzabili nei filtri/raggruppamenti dei Project.

> **Un solo valore per issue.** Dal 01/12/2026 Priority, Severity, Effort level, Start date e Target date
> sono **solo** Issue Field: i template e i progetti li mostrano come colonne, ma il valore sta sull'issue.
> Modificarlo dalla sidebar dell'issue o dalla colonna del progetto e la stessa cosa.

> La **stima** si valorizza tramite l'Issue Field org-level **Effort (numeric)** (pinnato al tipo
> User story), mentre **Iteration** e un **campo del Project** (Scrum): si valorizza quando l'issue
> e nel progetto e serve allo sprint. Sul template Kanban Iteration non e presente.

| Dove valorizzare | Campi |
|------------------|-------|
| **Nel form** (corpo issue) | Repro steps, Acceptance criteria, descrizioni, checklist |
| **Nella sidebar** (Issue Field org-level, visibili anche come colonne nel Project) | Priority, Severity, Effort level, Start date, Target date, **Effort (numeric)** (stima), Blocked, Detected in production, Bug categorization, ... |
| **Nel Project** (campo di board) | Status (specchio dello status nativo), Iteration (Scrum), 🚨 Alert (scritto dalle automazioni) |

## Come modificare i template

1. Modifica i file `.yml` in `.github/ISSUE_TEMPLATE/` della repo `.github`.
2. Sintassi: https://docs.github.com/communities/using-templates-to-encourage-useful-issues-and-pull-requests/syntax-for-issue-forms
3. Le modifiche si propagano subito a tutte le repo (sono default org-wide).
