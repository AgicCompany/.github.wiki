# Novità: status nativo delle issue (26/11/2026)

> ⚠️ Lo status nativo delle issue è una funzione GitHub in **public preview** (non GA): GitHub può cambiarne il comportamento.

## Cosa cambia

- Lo stato di un'issue è lo **status nativo** dell'issue: lo vedi e lo cambi nel menu in alto nella pagina dell'issue.
- La colonna del board di progetto e lo stato dell'issue sono sincronizzati nei due sensi: se cambi uno, cambia anche l'altro.
- Gli stati sono 7, uguali per tutti i tipi di issue:

| Stato | Significato |
|---|---|
| Backlog | Da analizzare, non pianificato |
| Todo | Pianificato o assegnato |
| In progress | In lavorazione |
| In review | In revisione o pronto per il test |
| Done | Completato: l'issue si chiude |
| Not planned | Non verrà svolto: l'issue si chiude |
| Duplicate | Duplicato di un'altra issue: l'issue si chiude |

## Cosa fare nel lavoro quotidiano

- Spostare una card in **Done** chiude l'issue; riportarla in uno stato aperto la riapre.
- Una PR in bozza collegata porta l'issue in **In progress**; una PR pronta per la review la porta in **In review**.
- **Item bloccato:** non è uno stato. Imposta il campo **Blocked = Yes** nella barra laterale dell'issue e rimettilo a **No** quando il blocco è risolto. Non usare più la label `blocked`. Nelle viste filtra con `blocked:Yes`.
- **Nuove issue:** nei progetti con il workflow *Auto-add to project* arrivano sul board da sole; negli altri progetti aggiungile dal pannello *Projects* dell'issue. Sul board partono in **Backlog**.

## Vecchi stati

New, In analysis → Backlog · Ready, To Do, Ready to work, Approved → Todo · Ready for qa, Validated by QA → In review · Blocked → In progress + Blocked = Yes · Removed → Not planned.

## Approfondimenti

[Guida 03 – Viste e filtri](https://github.com/AgicCompany/.github/blob/main/docs/03-viste-e-filtri.md#stati-status-nativo-delle-issue) · [[FAQ]]
