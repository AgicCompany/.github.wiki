# Grafici Insights nei template

**Data:** 26/11/2026 · **Riguarda:** chi lavora su un progetto e chi lo segue (team lead, project manager).

## In breve

- I template di progetto **agic_scrum** e **agic_kanban** contengono ora grafici **Insights** già configurati.
- Quando crei un progetto da un template, i grafici vengono copiati insieme a viste e campi: li trovi subito nella scheda **Insights** del progetto.
- Gli stessi grafici sono stati creati anche sui **progetti esistenti** (26–27/11/2026), al posto del grafico generico "Chart 1". I progetti senza i campi Severity, Priority e 🚨 Alert hanno solo i grafici che non li usano. Se un progetto non li ha, puoi ricrearli a mano con la configurazione indicata nella [guida 05](https://github.com/AgicCompany/.github/blob/main/docs/05-automazioni-processo.md#grafici-interattivi-insights-nei-template).

## I grafici

| Grafico | Scrum | Kanban | Cosa mostra |
|---|---|---|---|
| Burn up | ✅ | ✅ | Avanzamento complessivo del progetto nel tempo |
| Velocity | ✅ | — | Effort completato (Effort numeric) per ogni sprint |
| Avanzamento sprint | ✅ | — | Item di ogni sprint suddivisi per stato |
| Flusso cumulativo | — | ✅ | Item per stato nel tempo: una fascia che si allarga indica un collo di bottiglia |
| Throughput | — | ✅ | Item in Done nel tempo: la pendenza della linea indica il ritmo di completamento |
| Carico per persona | ✅ | ✅ | Lavoro aperto assegnato a ogni persona, per stato |
| Bug per severità | ✅ | ✅ | Bug aperti per gravità e priorità |
| Alert attivi | ✅ | ✅ | Item con un alert 🚨 attivo, per tipo di alert |

## Come usarli

- Apri il progetto e seleziona **Insights** in alto a destra; i grafici sono nell'elenco a sinistra.
- I grafici si aggiornano da soli con i dati del progetto. Velocity e Avanzamento sprint richiedono che gli item abbiano l'**Iteration**; Velocity richiede anche la stima **Effort (numeric)**.
- Puoi cambiare filtro o periodo per un'analisi veloce. Se salvi la modifica, cambia il grafico per tutti i membri del progetto.

## Approfondimenti

[Guida 05 – Automazioni di processo](https://github.com/AgicCompany/.github/blob/main/docs/05-automazioni-processo.md#grafici-interattivi-insights-nei-template) · [Guida 02 – Creazione progetti da template](https://github.com/AgicCompany/.github/blob/main/docs/02-creazione-progetti-da-template.md) · [[Tutte le novità|Novità]]
