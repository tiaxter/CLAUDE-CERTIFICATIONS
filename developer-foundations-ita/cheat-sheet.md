# Cheat sheet: Developer – Foundations

Tutto ciò che vale la pena tenere a mente l'ora prima dell'esame, in una sola pagina. I dati vengono dalla [guida ufficiale all'esame](../developer-foundations/exam-guide.pdf); le regole pratiche sono del maintainer, distillate dalle spiegazioni ufficiali.

[![Cheat sheet Claude Certified Developer – Foundations: dati dell'esame, pesi dei domini e regole che decidono le domande](../.github/assets/cheat-sheet-developer-foundations.png)](../.github/assets/cheat-sheet-developer-foundations.png "Visualizza il cheat sheet a grandezza naturale")

Salva o condividi la scheda qui sopra (in inglese); il foglio completo segue.

## L'esame

| | |
| --- | --- |
| Codice | CCDV-F |
| Item | 53, a scelta multipla e a risposta multipla |
| Tempo | 120 minuti, circa 2 minuti per item |
| Superamento | 720 su 1.000, punteggio scalato |
| Costo | 125 USD prima dello sconto partner |
| Validità | 12 mesi, rinnovo gratuito tramite assessment |

## Dove stanno i punti

```text
Applications and Integration        33,1%  ████████████████████████████████
Model Selection and Optimization    16,8%  ████████████████
Agents and Workflows                14,7%  ██████████████
Prompt and Context Engineering      11,0%  ███████████
Tools and MCPs                      10,6%  ██████████
Security and Safety                  8,1%  ████████
Claude Code                          3,1%  ███
Eval, Testing, and Debugging         2,6%  ██
```

Un solo dominio vale un terzo della prova. Claude Code ed Eval insieme valgono meno del 6%: non prepararli troppo solo perché ti sembrano familiari.

## Se non ricordi nient'altro

1. **È stop_reason a guidare il loop.** `tool_use` significa: esegui il tool, aggiungi il risultato, richiama l'API. `end_turn` significa: finito.
2. **Batch per volumi che tollerano la latenza.** Metà del costo, finestra di 24 ore, correlazione tramite `custom_id`, niente tool calling multi-turno dentro un batch.
3. **Metti in cache il prefisso stabile.** Prima system prompt e policy statici, poi il contenuto variabile, caching attivo. Riduce insieme latenza e costo.
4. **Imponi la struttura, poi valida, poi riprova passando l'errore.** Tool use più JSON schema. Non fidarti mai che il modello produca JSON valido solo perché glielo hai chiesto con fermezza.
5. **Percorso noto, workflow. Percorso ignoto, agente.** L'autonomia giustifica la sua complessità solo quando è il modello a dover scegliere la strada.
6. **I subagent isolano il contesto.** La delega tiene il lavoro intermedio prolisso fuori dalla finestra del chiamante.
7. **Fissa le versioni del modello in produzione.** Gli aggiornamenti diventano così modifiche valutate e non sorprese notturne.
8. **L'injection si sconfigge strutturalmente.** Separa il contenuto non attendibile dalle istruzioni e negagli l'accesso ai tool con conseguenze. Non chiedendo al modello di ignorarlo, non con un modello più grande.
9. **Privilegio minimo sui tool.** Una capacità che l'agente non possiede non può essere abusata. Rimuoverla batte finestre di conferma e logging.
10. **Server MCP per il riuso tra applicazioni.** Tool personalizzato per una sola app, Skill per le istruzioni, tool integrati per file e shell di base.
11. **Le descrizioni dei tool sono il meccanismo di selezione.** Descrizioni vaghe e sovrapposte causano scelte sbagliate. Differenziale o accorpa i tool.
12. **L'igiene del contesto batte una finestra più grande.** Pota l'output dei tool, compatta la cronologia, isola le sottoattività. Una finestra più grande rimanda lo stesso guasto a un costo maggiore.
13. **Il few-shot corregge formato e casi limite.** Aggiungere istruzioni no.
14. **Le trace localizzano il guasto.** Un ragionamento corretto su documenti sbagliati è un difetto del retrieval, non del modello.

## Le decisioni che l'esame verifica di continuo

| Requisito | Risposta |
| --- | --- |
| Lavoro massivo economico, risultati domani | Message Batches API |
| Stesso lungo preambolo a ogni chiamata | Riordina per un prefisso stabile, attiva il caching |
| L'output deve essere leggibile da una macchina | Tool use con JSON schema più retry su validazione |
| Capacità condivisa da più app | Server MCP |
| L'agente non deve mai fare X | Non dargli quel tool |
| Processo fisso in cinque passi | Workflow, con il modello usato al suo interno |
| Sessione lunga che si degrada | Pota, compatta, delega |

## Gestire il tempo

53 item in 120 minuti è un ritmo comodo, poco più di due minuti ciascuno. Il mio approccio:

- **Primo passaggio, circa 65 minuti.** Rispondi a ciò che sai. Le domande con codice si leggono lentamente: non lasciare che un lungo snippet ti mangi cinque minuti. Segnala e vai avanti.
- **Secondo passaggio, circa 35 minuti.** Lavora sulle domande segnalate. Quelle sulla meccanica dell'API in particolare tendono a risolversi dopo averne viste diverse: l'esame è coerente al suo interno su ciò che considera buona pratica.
- **Ultimi 20 minuti.** Rileggi ogni item a risposta multipla e verifica il numero di selezioni.

## Leggere una domanda per come è scritta

Ogni scenario dichiara un vincolo: costo, latenza, affidabilità, sicurezza o manutenibilità. Individualo nella prima frase, poi elimina. Lo schema è lo stesso in quasi ogni item: l'opzione corretta cambia la struttura del sistema, mentre i distrattori regolano un parametro, aggiungono un modello più grande o chiedono gentilmente al modello.

In particolare, diffida di qualsiasi opzione che contenga "aumenta max_tokens", "alza la temperature", "usa un modello più grande" o "aggiungi un'istruzione al prompt" quando il problema è correttezza, costo, formato o sicurezza. Sono le risposte sbagliate standard dell'esame.

## La mattina dell'esame

- Ripeti il system test sulla macchina d'esame, anche se la settimana scorsa era passato
- Chiudi tutto ciò che è nell'elenco delle applicazioni da chiudere prima del check-in, compresa l'app desktop di Claude
- Documento pronto, stanza sgombra, scrivania libera, secondo monitor scollegato
- Il check-in richiede più tempo di quanto pensi: inizia presto
- 135 minuti di permanenza: mangia prima

## Se hai un vuoto

Salta e vai avanti. Un item difficile costa un punto; bloccarsi ne costa diversi. In questo esame in particolare, gli item successivi spesso ti ricordano il concetto che ti serviva per uno precedente.

## Logistica del giorno d'esame

- Il nome sul documento deve corrispondere esattamente a quello della registrazione
- A libri chiusi. Niente appunti, niente documentazione, niente strumenti di traduzione
- Rispondi a tutto; le domande senza risposta valgono zero
- Gli item a risposta multipla indicano quante opzioni scegliere
- Circa 2 minuti per item; segnala e torna indietro invece di bloccarti

## Trappole

- Il modello più capace è raramente la risposta giusta a una domanda su costo o latenza
- La temperature non è quasi mai la soluzione a un problema di correttezza, formato o sicurezza
- Un try/catch che inghiotte silenziosamente gli errori non è mai il pattern robusto
- La formulazione del prompt non è un controllo di sicurezza, e le finestre di conferma non sono privilegio minimo

---

Dati verificati per l'ultima volta sulle fonti ufficiali il 2026-11-17. [Guida di studio](README.md) · [Appunti](notes.md) · [Domande di pratica](practice-questions.md) · [Esame simulato](mock-exam-1.md) · [Indice del repository](../README.md)
