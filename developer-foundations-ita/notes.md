# Appunti di studio: Developer – Foundations

I miei appunti di lavoro dalla preparazione a questo esame, organizzati secondo ciò che i pesi pubblicati delle competenze indicano come meritevole di attenzione. Condensano ciò che conta; non sostituiscono la [guida all'esame](../developer-foundations/exam-guide.pdf), e nulla qui proviene dall'esame reale, che è coperto da un accordo di riservatezza.

Il calcolo dei pesi che dovrebbe guidare il tuo tempo: Applications and Integration (33,1%) più Model Selection and Optimization (16,8%) più Agents and Workflows (14,7%) fanno quasi due terzi dell'esame. Claude Code (3,1%) ed Eval, Testing, and Debugging (2,6%) insieme valgono a malapena tre domande.

## Meccanica dell'API (il nucleo del 6,8% più tutto ciò che tocca)

- **Messages API**: lo stato della conversazione vive lato client; a ogni chiamata invii l'intera cronologia dei messaggi. Il system prompt imposta il comportamento persistente; i turni user e assistant portano il dialogo.

**Dove vive la conversazione.** Sul server non c'è alcuna sessione. Sei tu a
tenere la cronologia e a rinviarla, ed è per questo che una conversazione lunga
costa di più per turno di una breve.

```mermaid
flowchart LR
    subgraph You[La tua applicazione]
        H[(Cronologia dei messaggi)]
    end
    subgraph API[Anthropic API]
        M[Richiesta stateless]
    end
    H -->|system + tutti i turni finora| M
    M -->|un turno assistant| H
```

- **stop_reason** è il segnale di controllo: `end_turn` significa finito, `tool_use` significa eseguire il tool richiesto e restituire il risultato in un nuovo turno user. Un loop agentico è esattamente questo ciclo.

**Il loop dei tool.** Questo ciclo è l'intero comportamento agentico sull'API.
Lo guida `stop_reason`, e un agente è questo loop ripetuto fino a `end_turn`.

```mermaid
flowchart TD
    S[Invia messaggi + tool] --> R[Claude risponde]
    R --> C{stop_reason}
    C -->|end_turn| D[Finito: restituisci il contenuto al chiamante]
    C -->|tool_use| E[Esegui tu il tool richiesto]
    E --> F[Aggiungi il risultato come nuovo turno user]
    F --> S
    C -->|max_tokens| T[Troncato: alza il limite o dividi il compito]
```

Due cose che il diagramma rende evidenti e il testo no. Sei tu a eseguire il
tool, non Claude. E il risultato torna come turno **user**, motivo per cui la
cronologia cresce a ogni passaggio.

- Lo **streaming** riduce la latenza percepita, non il costo. **Visione** e input multiformato arrivano come content block.
- **Message Batches API**: per lavoro massivo che tollera la latenza. Metà del costo, risultati entro una finestra di 24 ore, correlazione tramite custom_id, niente tool calling multi-turno. Il compromesso batch contro tempo reale è uno scenario ricorrente: notturno e sensibile al costo significa batch.

**Batch o tempo reale.** È uno scenario che ritorna spesso, e si decide con una
domanda sola, non con il costo.

```mermaid
flowchart TD
    Q{Qualcuno sta aspettando il risultato?} -->|Sì| RT[Messages API, tempo reale]
    Q -->|No| B{Serve tool calling multi-turno?}
    B -->|Sì| RT
    B -->|No| BATCH[Message Batches API: metà del costo, finestra di 24 ore]
```

Il costo è la conseguenza, non il criterio. Chiediti prima chi sta aspettando.

- **Prompt caching**: metti prima il contenuto stabile (system prompt, policy, esempi) e per ultimo quello variabile, così il prefisso è riutilizzabile. Il caching riduce sia la latenza sia il costo; riordinare il prompt è spesso l'intera soluzione.

**Perché è l'ordine a decidere il risparmio.** La cache confronta un prefisso.
Qualsiasi elemento variabile messo all'inizio rompe la corrispondenza per tutto
ciò che segue, quindi lo stesso contenuto nell'ordine sbagliato non mette in
cache nulla.

```mermaid
flowchart LR
    subgraph Good[Cacheabile]
        direction LR
        A1[System prompt] --> A2[Policy] --> A3[Esempi] --> A4[Messaggio utente]
    end
    subgraph Bad[Non cacheabile]
        direction LR
        B1[Messaggio utente] --> B2[System prompt] --> B3[Policy] --> B4[Esempi]
    end
```

Nella seconda disposizione il prefisso cambia a ogni richiesta, quindi nulla di
ciò che segue può essere riutilizzato. Riordinare è spesso l'intera ottimizzazione.

## Scelta del modello e costi (16,8%)

- Haiku per lavoro semplice ad alto volume, Sonnet come scelta predefinita, Opus quando la profondità di ragionamento si ripaga. Extended e adaptive thinking e i livelli di effort scambiano latenza con qualità sui problemi difficili.
- I token sono l'unità di misura di tutto: mettili a budget, monitora l'utilizzo e ricorda che la context window limita la conversazione più la risposta.
- Le nuove release dei modelli possono cambiarne il comportamento. Fissa le versioni del modello in produzione e tratta gli aggiornamenti come modifiche da valutare, non come sostituzioni immediate.

## Agenti e workflow (14,7%)

- **Workflow contro agente**: se i passi sono noti in anticipo, orchestra un workflow; riserva un loop agentico autonomo ai compiti in cui è il modello a dover decidere il percorso. Vince la struttura affidabile più economica.
- Le gerarchie manager e supervisor delegano ai subagent; i subagent inoltre isolano il contesto, così una lunga indagine non inquina il thread principale.
- Gli hook danno controllo deterministico ai confini del loop: è così che si impongono guardrail che non ci si può fidare che un LLM applichi da sé.
- Sappi cosa ti offre il Claude Agent SDK rispetto a un loop scritto a mano o a framework come LangGraph, Strands o PydanticAI: il compromesso è controllo contro convenzione.

## Tool, Skills e MCP (10,6%)

La tabella decisionale a cui tornavo continuamente:

| Esigenza | Cosa usare |
| --- | --- |
| Capacità all'interno di una sola applicazione | Un tool personalizzato con uno schema chiaro |
| Capacità riutilizzabile tra applicazioni, mantenuta in modo indipendente | Un server MCP |
| Istruzioni e convenzioni riutilizzabili, non codice | Una Skill |
| Operazioni di base su file, shell e ricerca | I tool integrati |

- Le descrizioni dei tool sono prompt: il modello sceglie i tool leggendole, quindi tool simili richiedono descrizioni chiaramente differenziate.
- Rientrano nel programma l'esecuzione lato client contro lato server e i pattern di approvazione per le operazioni pericolose.

## Prompt, contesto e output (11,0% + 2,6%)

- System prompt per il comportamento duraturo, turno user per il compito. Gli esempi few-shot correggono formato e comportamento nei casi limite meglio di altre istruzioni.
- Deriva e gonfiamento del contesto si gestiscono potando l'output dei tool, compattando la cronologia e isolando le sottoattività nei subagent.
- Tratta l'output del modello come input non attendibile per il tuo sistema: valida l'output strutturato rispetto a uno schema, fai parsing difensivo e riprova passando l'errore di validazione.

## Sicurezza (8,1%)

La risposta modello dell'esame per la prompt injection, da memorizzare come schema: tratta i contenuti recuperati o forniti dall'utente come dati non attendibili, tienili separati dalle istruzioni attendibili e applica il privilegio minimo con guardrail o hook, così che il testo iniettato non possa innescare azioni sensibili. Modelli più grandi, temperature più alta o richieste gentili nel system prompt sono tutte risposte sbagliate. I segreti stanno in archivi gestiti, mai nei prompt o nel codice; i dati personali (PII) vanno ridotti al minimo prima di arrivare al modello.

## Elenco da ripassare

53 domande, 120 minuti, 720 su 1.000 per superarlo, a libri chiusi, 125 $ di listino, conta per i requisiti di tier partner, credenziale valida 12 mesi con rinnovo gratuito, attese per ripetere l'esame di 14, 30 e poi 90 giorni.

---

Questi appunti sono un riassunto personale del maintainer e non hanno valore ufficiale. [Guida di studio](README.md) · [Indice del repository](../README.md)
