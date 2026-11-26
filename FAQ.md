# FAQ

Domande e problemi ricorrenti nell'uso quotidiano. Per approfondimenti, le [guide `docs/`](https://github.com/AgicCompany/.github/tree/main/docs).

## Issue e template

**Come apro una issue con il template corretto?**
Crea una nuova issue e scegli l'**Issue Form** del tipo giusto (Epic, Feature, User story, Task, Bug, Impediment, Spike). Vedi [guida 01](https://github.com/AgicCompany/.github/blob/main/docs/01-issue-types-e-template.md).

**Che differenza c'è tra i vari tipi di issue?**
Ogni tipo rappresenta un livello o una natura di lavoro (dall'Epic di alto livello al Task operativo, fino a Bug/Impediment/Spike). Vedi [guida 01](https://github.com/AgicCompany/.github/blob/main/docs/01-issue-types-e-template.md).

## Board e stati

**Ho creato una issue ma non la vedo sulla board.**
Collegare la repo al progetto non basta. L'issue arriva sulla board da sola solo se nel progetto è attivo il workflow **Auto-add to project** per quella repo (si configura a mano, da *⋯ → Workflows*). Altrimenti va **aggiunta al progetto** dal pannello laterale dell'issue (sezione *Projects*) oppure dalla board con *Add item*. Vedi [guida 02](https://github.com/AgicCompany/.github/blob/main/docs/02-creazione-progetti-da-template.md#popolamento-automatico-del-board-auto-add-to-project).

**Cosa significano gli stati (Status)?**
Sono gli stati nativi delle issue GitHub (public preview): `Backlog` (da analizzare) → `Todo` (pianificata o assegnata) → `In progress` (in corso) → `In review` (in revisione) → `Done` (completata). `Not planned` e `Duplicate` chiudono l'issue senza lavoro. Un item fermo per un impedimento non cambia stato: ha il campo **Blocked** = `Yes`. Vedi [guida 03](https://github.com/AgicCompany/.github/blob/main/docs/03-viste-e-filtri.md#stati-status-nativo-delle-issue).

**Perché il mio item non appare nello sprint corrente? (Scrum)**
Nei progetti Scrum, in genere perché non ha l'**iteration** (sprint) assegnata o è ancora in Backlog. Vedi [guida 03](https://github.com/AgicCompany/.github/blob/main/docs/03-viste-e-filtri.md). Nei progetti **Kanban** non ci sono sprint: il lavoro scorre tra gli stati della board.

## Automazioni

**Cos'è il badge 🚨 Alert su alcuni item?**
Segnala item che richiedono attenzione (scaduti, bug critici, bloccati, fermi, in scadenza…). Regole complete nella [guida 04](https://github.com/AgicCompany/.github/blob/main/docs/04-project-alerts.md).

**Da dove arriva il riepilogo settimanale sul progetto?**
È il **Digest** automatico. Anche le metriche sono calcolate in automatico: **velocity** nei progetti Scrum, **throughput** del flusso nei progetti Kanban. Vedi [guida 05](https://github.com/AgicCompany/.github/blob/main/docs/05-automazioni-processo.md).

## Progetti

**Come si crea un nuovo progetto?**
Partendo dai template dell'organizzazione (**agic_scrum_template** o **agic_kanban_template**). Vedi [guida 02](https://github.com/AgicCompany/.github/blob/main/docs/02-creazione-progetti-da-template.md).
