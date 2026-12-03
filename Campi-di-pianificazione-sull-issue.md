# Campi di pianificazione sull'issue

**Data:** 01/12/2026 · **Riguarda:** chi lavora con issue e board di progetto in AgicCompany.

## In breve

- **Priority**, **Severity**, **Effort level**, **Start date** e **Target date** hanno ora **un solo valore**, che sta sull'issue.
- Puoi impostarli dalla barra laterale dell'issue oppure dalla colonna del board: è lo stesso valore.
- I progetti esistenti e i template sono già stati aggiornati: **non devi fare nulla**. Nessun valore è andato perso.

## Perché cambia

Fino a oggi questi campi esistevano due volte: come campo del board di progetto e come campo dell'issue (Issue Field di organizzazione). Le due copie potevano avere valori diversi, e alert, digest e grafici leggevano solo il campo del board. Un valore impostato dalla barra laterale dell'issue non generava alert.

Ora resta solo il campo dell'issue, come per lo stato (vedi [[Status nativo delle issue|Status-nativo-delle-issue]]), la stima **Effort (numeric)** (story point oppure ore) e il campo **Blocked**.

## Dove li trovi

| Dove | Cosa vedi |
|---|---|
| Pagina dell'issue, barra laterale, sezione **Fields** | Priority, Severity, Effort level, Start date, Target date |
| Board di progetto (Backlog, Board, Bug tracking) | Le stesse colonne di prima, con lo stesso valore dell'issue |
| Roadmap | Le barre usano Start date e Target date dell'issue |
| Insights › **Bug per severità** | Severity e Priority dell'issue |

Restano campi del board solo **Status** (specchio dello stato dell'issue), **Iteration** (progetti Scrum) e **🚨 Alert** (lo scrivono le automazioni).

## Filtri

I filtri non cambiano: per esempio `priority:High`, `severity:"1 - Critical"` e `target-date:` (seguito da una data) funzionano come prima.

## Cosa è stato fatto sui progetti esistenti

1. I valori presenti solo nel campo del board sono stati copiati sull'issue.
2. Dove i due valori erano diversi, è stato tenuto il valore dell'issue, salvo decisione diversa del responsabile del progetto.
3. I campi del board sono stati sostituiti dai campi dell'issue con lo stesso nome.
4. Colonne delle viste, card della Board, Roadmap e grafico "Bug per severità" sono stati ricollegati e verificati.

Progetti aggiornati: tutti i progetti di lavoro creati dai template standard e i template [agic_scrum](https://github.com/orgs/AgicCompany/projects/8) e [agic_kanban](https://github.com/orgs/AgicCompany/projects/9). I nuovi progetti creati dai template hanno già i campi dell'issue.

## Cosa non cambia

Tipi di issue, Issue Form, stati, viste dei progetti, alert e digest restano come prima. Le regole degli alert (Scaduto, In scadenza, Bug critico, Priorità alta in backlog) usano gli stessi valori.

## Approfondimenti

[Guida 01 – Issue e template](https://github.com/AgicCompany/.github/blob/main/docs/01-issue-types-e-template.md#campi-org-level-vs-campi-nel-form) · [Guida 04 – Project Alerts](https://github.com/AgicCompany/.github/blob/main/docs/04-project-alerts.md#configurazione-delle-regole) · [[FAQ]] · [[Tutte le novità|Novità]]
