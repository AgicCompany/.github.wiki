# Status nativo delle issue

**Data:** 26/11/2026 · **Riguarda:** chi lavora con issue e board di progetto in AgicCompany.

> ⚠️ Lo status nativo delle issue è una funzione GitHub in **public preview** (non GA): GitHub può cambiarne il comportamento.

## In breve

- Lo stato appartiene ora all'**issue** e non più solo al board di progetto.
- Gli stati sono **7, uguali in tutti i progetti** dell'organizzazione.
- Un item bloccato si segna con il campo **Blocked = Yes**, non più con la label `blocked`.
- I progetti esistenti sono già stati convertiti: **non devi fare nulla** sulle issue che esistono già.

## Perché cambia

Fino a oggi lo stato era un campo del board di progetto e ogni progetto aveva nomi diversi (Ready, Approved, Blocked, Removed…). Il 23/11/2026 GitHub ha introdotto uno stato nativo nell'issue. Lo usiamo come unica fonte: l'issue ha lo stesso stato nella sua pagina, negli elenchi delle issue e su ogni board in cui compare. Le automazioni (alert, digest, metriche) leggono questo stato.

## Gli stati

| Stato | Quando usarlo | Issue |
|---|---|---|
| Backlog | Da analizzare, non ancora pianificato | aperta |
| Todo | Pianificato o assegnato a una persona | aperta |
| In progress | In lavorazione | aperta |
| In review | In revisione o pronto per il test | aperta |
| Done | Completato | chiusa |
| Not planned | Non verrà svolto | chiusa |
| Duplicate | Duplicato di un'altra issue (va indicata l'issue originale) | chiusa |

## Come cambiare lo stato

- **Dalla pagina dell'issue:** usa il menu dello stato in alto nella pagina.
- **Dal board di progetto:** sposta la card nella colonna. Lo stato dell'issue si aggiorna da solo in pochi secondi, e vale anche il contrario.
- **In automatico:**
  - assegnare una persona porta l'issue in Todo;
  - una PR in bozza collegata la porta in In progress;
  - una PR pronta per la review la porta in In review;
  - il merge di una PR con "closes #n" la chiude in Done.
- Spostare la card in Done, Not planned o Duplicate **chiude** l'issue; riportarla in uno stato aperto la **riapre**.

## Item bloccati

1. Nella barra laterale dell'issue imposta il campo **Blocked** su **Yes**.
2. Lascia l'issue nel suo stato (di solito In progress): bloccato non è uno stato.
3. Quando il blocco è risolto, rimetti Blocked su **No**.

Nei progetti Kanban un item con Blocked = Yes e senza aggiornamenti da più di 2 giorni riceve l'alert 🔴 Bloccato; il digest settimanale conta gli item bloccati. Per vederli in una vista usa il filtro `blocked:Yes`. La label `blocked` non si usa più: le issue che l'avevano sono già state convertite.

## Nuove issue sul board

Nei progetti con il workflow *Auto-add to project* attivo, le nuove issue della repo arrivano sul board da sole. Negli altri progetti aggiungile dal pannello *Projects* dell'issue. Sul board partono in **Backlog**.

## Cosa è stato fatto sui progetti esistenti

Gli stati delle issue sono stati convertiti in automatico. Le issue chiuse non sono state riaperte né modificate.

| Vecchio stato | Nuovo stato |
|---|---|
| New, In analysis | Backlog |
| Ready, To Do, Ready to work, Approved | Todo |
| Ready for qa, Validated by QA | In review |
| Blocked | In progress + Blocked = Yes |
| Removed | Not planned |

## Cosa non cambia

Tipi di issue, Issue Form, campi (Priority, Severity, Effort…), viste dei progetti, alert e digest restano come prima. Dal 01/12/2026 Priority, Severity, Effort level e le date hanno un solo valore sull'issue: vedi [[Campi di pianificazione sull'issue|Campi-di-pianificazione-sull-issue]].

## Approfondimenti

[Guida 03 – Viste e filtri](https://github.com/AgicCompany/.github/blob/main/docs/03-viste-e-filtri.md#stati-status-nativo-delle-issue) · [[FAQ]] · [[Tutte le novità|Novità]]
