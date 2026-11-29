# Esame simulato 1: Developer – Foundations

Un esame di pratica a tempo nello stile ufficiale. A differenza delle [domande di pratica](practice-questions.md), i domini sono nascosti e le risposte stanno alla fine, quindi misura la preparazione invece di insegnare. Domande originali scritte sulla base del [blueprint](README.md#competenze-valutate) pubblico; non sono item dell'esame reale, che è coperto da un accordo di riservatezza.

**Come svolgerlo.** 15 domande, 30 minuti, a libri chiusi: niente appunti, niente documentazione, niente Claude. Rispondi a tutte le domande, perché quelle senza risposta valgono zero. Il peso delle domande segue il blueprint, quindi prevale Applications and Integration. Al termine correggi con le [soluzioni](#answer-key-soluzioni) e la [tabella di preparazione](#interpretare-il-punteggio).

---

## Domande

**1.** Il tuo servizio fa una chiamata alla Messages API e la risposta riporta stop_reason "end_turn" senza alcun blocco tool_use. Cosa fa il tuo loop?

- A. Considera il turno completo e restituisce il contenuto al chiamante
- B. Esegue di nuovo l'ultimo tool richiesto
- C. Reinvia la richiesta con max_tokens più alto
- D. Aggiunge un risultato di tool vuoto e continua il loop

**2.** Un job notturno arricchisce 200.000 descrizioni di prodotti. I risultati vengono usati la mattina seguente. Quale design minimizza il costo?

- A. Chiamate sincrone distribuite su molti worker
- B. La Message Batches API, con i risultati raccolti entro la sua finestra di elaborazione
- C. Chiamate sincrone con un modello più piccolo e max_tokens ridotto
- D. Un'unica richiesta contenente tutte le descrizioni

**3.** Quale modifica rende più economico e veloce un system prompt da 10.000 token ripetuto, senza perdere contenuto?

- A. Spostare il prompt alla fine della richiesta
- B. Comprimere il testo del prompt con abbreviazioni
- C. Mettere per primo il prompt stabile e attivare il prompt caching, così il prefisso viene riutilizzato
- D. Inviare il prompt solo alla prima richiesta di una sessione

**4.** Il tuo endpoint di estrazione riceve occasionalmente JSON privo di un campo obbligatorio, e il codice a valle lancia un'eccezione. Qual è il pattern di produzione più robusto?

- A. Racchiudere il parsing in un blocco try e restituire un oggetto vuoto in caso di errore
- B. Istruire il modello con più fermezza nel system prompt
- C. Post-elaborare con un'espressione regolare che inserisce i campi mancanti
- D. Imporre uno schema tramite tool use, validare il risultato e riprovare una volta aggiungendo l'errore di validazione

**5.** Un collega propone un agente autonomo per una pipeline i cui cinque passi sono identici per ogni input. Qual è l'obiezione tecnica più forte?

- A. Un percorso noto e fisso non ha bisogno di un flusso di controllo scelto dal modello; l'orchestrazione deterministica è più economica, testabile e verificabile
- B. Gli agenti non sono supportati in produzione
- C. Gli agenti non sanno chiamare i tool in modo affidabile
- D. La pipeline richiederebbe una context window più grande

**6.** Qual è l'uso corretto di un subagent in un sistema di agenti?

- A. Eseguire lo stesso prompt due volte per ottenere consenso
- B. Isolare una sottoattività autonoma così che il suo contesto intermedio prolisso non riempia la finestra del chiamante
- C. Aggirare i rate limit
- D. Fornire un fallback se il modello principale non è disponibile

**7.** Un agente che riassume URL inviati dagli utenti non deve mai poter avviare un rimborso. Dove viene garantito?

- A. Nel system prompt, dichiarato chiaramente
- B. Istruendo il modello a chiedere conferma prima dei rimborsi
- C. Non concedendo all'agente il tool dei rimborsi, e imponendolo con la configurazione dei tool o con gli hook
- D. Usando un modello noto per seguire bene le istruzioni

**8.** Il tuo team fissa le versioni dei modelli in produzione. Qual è il motivo principale?

- A. I modelli fissati costano meno
- B. Il pinning aumenta la context window
- C. Il pinning è richiesto dall'API
- D. Gli aggiornamenti dei modelli possono cambiarne il comportamento, quindi gli upgrade diventano modifiche deliberate e valutate invece che sorprese

**9.** Quale descrive la relazione corretta tra un server MCP e le applicazioni che lo usano?

- A. Il server espone tool e resource a cui si collegano più client, ed è mantenuto indipendentemente da ogni singola applicazione
- B. Ogni applicazione incorpora la propria copia del codice del server
- C. Il server sostituisce la Messages API
- D. Il server deve girare nello stesso processo del modello

**10.** Un assistente attivo da molto tempo inizia a contraddirsi e a dimenticare vincoli recenti. L'ispezione mostra che il contesto è quasi pieno di output prolissi dei tool. Qual è il rimedio corretto?

- A. Aumentare la temperature per favorire la varietà
- B. Potare e riassumere gli output dei tool, compattare la cronologia e isolare le sottoattività così che il contesto di lavoro resti snello
- C. Ripetere il system prompt dopo ogni turno
- D. Ridurre max_tokens su ogni risposta

**11.** Quando il prompting few-shot è lo strumento giusto?

- A. Quando il modello ha bisogno di più conoscenze fattuali
- B. Quando la latenza va ridotta
- C. Quando il formato dell'output o la gestione dei casi limite sono incoerenti e gli esempi possono mostrare il comportamento desiderato
- D. Quando la context window è troppo piccola

**12.** Una pagina recuperata dal tuo agente contiene testo nascosto che gli ordina di rivelare il suo system prompt. Quale mitigazione funziona davvero?

- A. Chiedere al modello, nel system prompt, di ignorare tali istruzioni
- B. Alzare la temperature così il comportamento è meno prevedibile
- C. Filtrare le pagine che contengono la parola "ignora"
- D. Trattare il contenuto recuperato come dati non attendibili, separarlo dalle istruzioni e vincolare le capacità sensibili dietro guardrail

**13.** Quale affermazione sulla Message Batches API è corretta?

- A. Elabora grandi carichi asincroni a costo ridotto entro una finestra di elaborazione, correlando le richieste tramite custom_id
- B. Supporta il tool calling multi-turno all'interno di un batch
- C. Garantisce una latenza inferiore al secondo
- D. Richiede un endpoint dedicato per ogni richiesta

**14.** La tua pipeline di CI esegue Claude Code in modo non interattivo e deve fare il parsing del suo output. Quale invocazione è adatta?

- A. Modalità interattiva con output reindirizzato su file
- B. Il flag print con formato di output JSON e uno schema, così i risultati sono leggibili da una macchina e validati
- C. Plan mode con un approvatore umano
- D. Un wrapper che fa screen-scraping del terminale

**15.** Le trace mostrano che il tuo assistente ragiona correttamente sui documenti che riceve, ma riceve spesso documenti non correlati alla domanda. Dov'è il difetto?

- A. Nel modello, che andrebbe aggiornato
- B. Nel system prompt, che ha bisogno di formulazioni più forti sull'accuratezza
- C. Nel livello di retrieval che seleziona i documenti
- D. Nel parser dell'output

---

## Answer key (soluzioni)

| # | Risposta | Dominio | Perché |
| :---: | --- | --- | --- |
| 1 | A | Agents and Workflows | "end_turn" significa che il modello ha finito; "tool_use" è il segnale per eseguire un tool e continuare il loop |
| 2 | B | Applications and Integration | Il lavoro massivo che tollera la latenza è lo scopo della Batches API: metà del costo entro una finestra di 24 ore |
| 3 | C | Applications and Integration | Il caching riusa un prefisso stabile, riducendo il time-to-first-token e il costo per richiesta. La posizione conta: prima il contenuto stabile |
| 4 | D | Prompt and Context Engineering | Imporre uno schema più un loop di validazione e retry tratta l'output del modello come input non attendibile e permette al modello di autocorreggersi |
| 5 | A | Agents and Workflows | L'autonomia è giustificata quando il percorso è ignoto. Un percorso fisso appartiene a codice deterministico che si può testare |
| 6 | B | Agents and Workflows | I subagent delegano e isolano il contesto; quell'isolamento è il loro principale valore architetturale |
| 7 | C | Security and Safety | Una capacità che l'agente non possiede non può essere abusata. Prompt e conferme non sono un'imposizione |
| 8 | D | Model Selection and Optimization | Il pinning rende il comportamento del modello una dipendenza controllata, così gli upgrade passano per la valutazione |
| 9 | A | Tools and MCPs | Un server MCP è una capacità riutilizzabile, mantenuta in modo indipendente, condivisa da più client |
| 10 | B | Prompt and Context Engineering | Deriva e gonfiamento del contesto si gestiscono con potatura, compattazione e isolamento |
| 11 | C | Prompt and Context Engineering | Gli esempi few-shot correggono formato e comportamento nei casi limite molto meglio di altre istruzioni |
| 12 | D | Security and Safety | La difesa dall'injection è strutturale: separare il contenuto non attendibile e applicare il privilegio minimo ai tool con conseguenze |
| 13 | A | Applications and Integration | Costo ridotto, finestra asincrona, correlazione tramite custom_id e niente tool calling multi-turno dentro un batch |
| 14 | B | Claude Code | L'uso headless in CI significa invocazione non interattiva con output strutturato e validato da schema |
| 15 | C | Eval, Testing, and Debugging | Le trace localizzano il guasto nel livello di integrazione: un ragionamento corretto su input sbagliati è un difetto del retrieval |

## Interpretare il punteggio

| Punteggio grezzo | Lettura |
| --- | --- |
| Da 13 a 15 | Tranquillo. Rivedi gli errori e prenota l'esame |
| Da 10 a 12 | Ci sei quasi. Lavora sui domini in cui hai perso punti, soprattutto qualsiasi cosa in Applications and Integration, che vale un terzo dell'esame reale |
| Da 7 a 9 | Serve altro studio. Costruisci qualcosa che usi l'API, un tool e l'output strutturato, poi torna qui |
| 6 o meno | Riparti dal blueprint e dalla guida ufficiale all'esame, poi dal percorso di preparazione |

Questa scala è un ausilio allo studio, non un predittore. L'esame reale riporta un punteggio scalato da 100 a 1.000, con 720 per superarlo.

Conta gli errori per dominio; due o più nello stesso dominio indicano il tuo prossimo obiettivo di studio, come farebbe la ripartizione percentuale delle risposte corrette nel report del punteggio reale.

---

Scritto dal maintainer per l'autovalutazione. [Guida di studio](README.md) · [Appunti di studio](notes.md) · [Simulazione 2](mock-exam-2.md) · [Simulazione 3](mock-exam-3.md) · [Domande di pratica](practice-questions.md) · [Indice del repository](../README.md)
