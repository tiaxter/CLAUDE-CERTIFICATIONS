# Claude Certified Developer – Foundations

La certificazione Claude Certified Developer – Foundations attesta che una persona sa costruire, integrare e mettere in produzione applicazioni, agenti e workflow di livello professionale sulla piattaforma Claude. Copre la Claude API e gli SDK client, il Claude Agent SDK, Claude Code, il prompt e context engineering, la valutazione e il debugging, la scelta del modello e la gestione dei costi, la sicurezza e lo sviluppo di tool e server MCP.

Questa pagina riassume la guida ufficiale all'esame e le pagine del programma. La [guida all'esame](../developer-foundations/exam-guide.pdf) (versione 1.0, in vigore da luglio 2026) è il riferimento autorevole; gli appunti di studio del maintainer per questo esame sono in [notes.md](notes.md), con domande di pratica originali in [practice-questions.md](practice-questions.md) e un [esame simulato](mock-exam-1.md) a tempo. Il [cheat sheet](cheat-sheet.md) condensa tutta questa pagina in un solo foglio stampabile per il giorno prima.

> [!NOTE]
> Traduzione italiana non ufficiale. I nomi dei domini sono lasciati in inglese, come compaiono nella guida ufficiale e all'esame (che si sostiene in inglese o giapponese). La versione originale in inglese è in [developer-foundations](../developer-foundations/README.md).

## Dati dell'esame

| Voce | Dettaglio |
| --- | --- |
| Codice esame | CCDV-F |
| Domande | 53 item a scelta multipla e a risposta multipla |
| Tempo limite | 120 minuti, con circa 135 minuti di permanenza complessiva |
| Erogazione | Pearson VUE, online con proctoring o in un test center |
| Punteggio minimo | 720 su una scala da 100 a 1.000 |
| Costo | 125 USD, prima di eventuali [sconti per tier partner](../guide/faq.md#pricing-and-discounts) |
| Validità | 12 mesi dalla data di conseguimento |
| Prerequisiti | Nessuno. Nessun corso è obbligatorio |
| Lingua | Inglese |

Per registrarsi serve un indirizzo email aziendale di un partner riconosciuto nel Claude Partner Network. Questa certificazione conta ai fini dei requisiti di tier del Claude Partner Network.

## A chi si rivolge

La certificazione è pensata per professionisti tecnici che costruiscono e rilasciano sistemi basati su LLM: ingegneri AI e machine learning, technical lead e senior software engineer che lavorano tra requisiti di business e implementazione. Non è pensata per utenti non tecnici, per chi non ha esperienza pratica di sviluppo software, né per ruoli limitati alla sola scrittura di prompt.

## Esperienza consigliata

La guida all'esame consiglia, ma non richiede:

- Da uno a cinque anni di esperienza in ingegneria del software
- Almeno sei mesi di esperienza pratica con Claude o sistemi LLM paragonabili
- Padronanza di Python e/o TypeScript
- Dimestichezza con API REST e strumenti da riga di comando
- Una comprensione operativa dei fondamenti degli LLM, degli agenti, della gestione del contesto e di MCP

## Competenze valutate

| # | Dominio (traduzione) | Peso |
| :---: | --- | :---: |
| 1 | Agents and Workflows (agenti e workflow) | 14,7% |
| 2 | Applications and Integration (applicazioni e integrazione) | 33,1% |
| 3 | Claude Code | 3,1% |
| 4 | Eval, Testing, and Debugging (valutazione, test e debugging) | 2,6% |
| 5 | Model Selection and Optimization (scelta del modello e ottimizzazione) | 16,8% |
| 6 | Prompt and Context Engineering (ingegneria di prompt e contesto) | 11,0% |
| 7 | Security and Safety (sicurezza) | 8,1% |
| 8 | Tools and MCPs (tool e MCP) | 10,6% |

```mermaid
%%{init: {"theme": "base", "themeVariables": {"pie1": "#d97757", "pie2": "#c9a227", "pie3": "#7d8c5c", "pie4": "#7a93ab", "pie5": "#a17ba5", "pie6": "#5f9c93", "pie7": "#c8b08a", "pie8": "#cfa18c", "pieOpacity": "1"}}}%%
pie showData
    "Applications and Integration" : 33.1
    "Model Selection and Optimization" : 16.8
    "Agents and Workflows" : 14.7
    "Prompt and Context Engineering" : 11.0
    "Tools and MCPs" : 10.6
    "Security and Safety" : 8.1
    "Claude Code" : 3.1
    "Eval, Testing, and Debugging" : 2.6
```

A differenza degli altri esami, questo blueprint pubblica un peso per ogni singola competenza. Tra parentesi è indicata la quota sull'esame complessivo.

**Dominio 1: Agents and Workflows (14,7%)**

- Architettura degli agenti (4,5%): criteri di scelta tra workflow e agente, gerarchie manager e supervisor, il ruolo dei subagent
- Costruzione degli agenti (5,3%): il Claude Agent SDK, loop e harness di agenti personalizzati, agenti gestiti self-hosted contro ospitati da Anthropic, hook per azioni deterministiche
- Pattern e framework per agenti (4,9%): loop di tool use, subagent, memoria, gestione della context window e framework di astrazione come Strands, LangGraph e PydanticAI

**Dominio 2: Applications and Integration (33,1%)**

- Comprensione dei requisiti (3,4%) e gestione del ciclo di vita dei sistemi (2,8%)
- Meccanica della Claude API (6,8%): messaggi, tool, streaming, visione, thinking, caching, fornitori terzi, scelta tra batch e tempo reale
- Fondamenti di ingegneria del software (7,4%): REST, JSON, programmazione asincrona, controllo di versione, code review, refactoring
- Progettazione di applicazioni Claude (8,6%): come Claude interpreta le istruzioni in Claude Code, Desktop, claude.ai, l'API e gli SDK; confini dei contenuti; progettazione degli schemi; igiene delle sessioni; gestione dei plugin
- Gestione della configurazione (4,1%): file CLAUDE.md, settings.json, pinning della versione del modello, versionamento dei prompt, dipendenze dei plugin

**Dominio 3: Claude Code (3,1%)**

- Componenti principali (Rules, Skills, Commands, Agents, Agent Memory), gestione delle sessioni, slash command, modalità headless e streaming, la gerarchia di CLAUDE.md e settings.json

**Dominio 4: Eval, Testing, and Debugging (2,6%)**

- Identificazione del tipo di errore, strategie di recupero, analisi delle trace e isolamento dei problemi tra il livello di integrazione e l'output del modello

**Dominio 5: Model Selection and Optimization (16,8%)**

- Fondamenti degli LLM (5,2%): token, context window, campionamento, non determinismo, fast mode, extended e adaptive thinking, livelli di effort, prompting da zero-shot a multi-shot
- Fondamenti tecnici (6,1%): SDK che incapsulano API REST, websocket
- Scelta del modello e compromessi (2,7%): casi d'uso di Opus, Sonnet e Haiku; qualità, latenza e costo; cambiamenti di comportamento incompatibili tra una release e l'altra
- Gestione di costi e token (2,8%): monitoraggio dell'utilizzo, modellazione dei costi, prompt caching e checkpoint della cache

**Dominio 6: Prompt and Context Engineering (11,0%)**

- Context engineering (3,8%): gestione della context window, prevenzione di deriva e gonfiamento, potatura dell'output dei tool, compattazione, isolamento del contesto tramite subagent
- Prompt engineering (4,6%): chiarezza delle istruzioni, esempi few-shot, posizionamento nel system prompt o nel turno utente, vincoli sull'output, rifinitura iterativa, sanificazione dell'input
- Gestione dell'output (2,6%): pattern di output strutturato, validazione delle risposte, parsing difensivo, scetticismo verso output apparentemente sicuri di sé

**Dominio 7: Security and Safety (8,1%)**

- Sicurezza delle applicazioni AI (3,2%): mitigazione della prompt injection, difesa dai jailbreak, gestione dell'input non attendibile, prevenzione della fuga di dati, gestione dei dati personali (PII)
- Guardrail e rilascio sicuro (2,3%): policy sui contenuti, guardrail a più livelli, privilegio minimo, gestione di identità e accessi
- Hook di Claude come guardrail (1,0%) e gestione di identità, segreti e chiavi (1,6%)

**Dominio 8: Tools and MCPs (10,6%)**

- Implementazione dei tool (4,4%): function calling, scrittura delle descrizioni dei tool, gestione degli errori, tool lato client contro lato server, pattern di approvazione
- Sviluppo di server MCP (2,1%): scrittura, deployment, resources, tools, prompts, trasporti stdio e socket
- Personalizzazione agentica (4,1%): compromessi tra tool integrati, tool personalizzati, Skills e MCP

## Documenti ufficiali

| Documento | Copia locale | Fonte |
| --- | --- | --- |
| Guida all'esame | [PDF](../developer-foundations/exam-guide.pdf) | [Pagina certificazioni della Partner Academy](https://anthropic-partners.skilljar.com/page/partner-certifications) |
| Policy d'esame | [PDF](../guide/anthropic-certification-exam-policy.pdf) | Stessa pagina |
| Termini e condizioni | [PDF](../guide/certification-terms-and-conditions.pdf) | Stessa pagina |

Registrazione: [Claude Certified Developer – Foundations Certification](https://anthropic-partners.skilljar.com/claude-certified-developer-foundations-certification). Corsi di preparazione: [percorso di preparazione Developer – Foundations](https://anthropic-partners.skilljar.com/path/claude-certified-developer-foundations) (5 corsi). La procedura di registrazione è descritta in [Registration and scheduling](../guide/registration.md).

## Prepararsi

Tutto quanto sopra riprende materiale ufficiale. I consigli che seguono sono la raccomandazione di questo repository.

Ordine di lavoro suggerito:

1. Leggi la guida all'esame per intero e autovalutati su ogni competenza della sezione 6. I pesi pubblicati per ciascuna competenza rendono le priorità inequivocabili: Applications and Integration da solo vale un terzo dell'esame, e i primi quattro domini ne coprono circa tre quarti.
2. Completa il [percorso di preparazione Developer](https://anthropic-partners.skilljar.com/path/claude-certified-developer-foundations). I corsi pubblici [Building with the Claude API](https://anthropic-partners.skilljar.com/claude-with-the-anthropic-api), [Introduction to Model Context Protocol](https://anthropic-partners.skilljar.com/introduction-to-model-context-protocol) e [Claude Code in Action](https://anthropic-partners.skilljar.com/claude-code-in-action) corrispondono direttamente ai domini più pesanti.
3. Costruisci e gestisci almeno un'applicazione Claude che usi l'API, integri un tool, applichi prompt e context engineering e includa pratiche di base di sicurezza e valutazione. È la stessa guida a fissare questo livello di preparazione.
4. Studia le meccaniche dell'API che magari non usi ogni giorno: Message Batches API, prompt caching, streaming, tool_choice e gestione di stop_reason compaiono tutti nel blueprint o nel materiale di esempio.
5. Risolvi le tre domande di esempio della sezione 8 e leggi la spiegazione di ciascuna, compreso il motivo per cui le opzioni sbagliate sono sbagliate.

Punti da tenere presenti prima di prenotare:

- I due domini più piccoli, Claude Code (3,1%) ed Eval, Testing, and Debugging (2,6%), insieme valgono meno del 6% dell'esame. Distribuisci il tempo di studio in base al peso, non a quanto un argomento ti sembra familiare.
- Le spiegazioni degli esempi premiano la Message Batches API per lavori ad alto volume che tollerano la latenza, l'isolamento dei contenuti non attendibili più guardrail a privilegio minimo contro la prompt injection, e i server MCP per tool riutilizzabili tra più applicazioni.
- L'esame è a libri chiusi, in inglese o giapponese, e non esiste un esame di prova ufficiale.

## Certificazioni correlate

- [Claude Certified Associate – Foundations](../associate-foundations/README.md), per chi non sviluppa ma applica Claude ai workflow aziendali
- [Claude Certified Architect – Foundations](../architect-foundations/README.md), che verifica molte delle stesse tecnologie dal punto di vista della progettazione e dei compromessi
- [Claude Certified Architect – Professional](../architect-professional/README.md), per la progettazione end-to-end delle soluzioni e la governance su scala enterprise

---

Dati verificati per l'ultima volta sulle fonti ufficiali il 2026-11-17. [Indice del repository](../README.md)
