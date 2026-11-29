# Esame simulato 3: Developer – Foundations

Il terzo e ultimo esame di pratica a tempo, con altre quindici domande che non compaiono altrove in questo repository. Tienilo per la settimana in cui intendi prenotare: affrontato a freddo, dopo la [prima](mock-exam-1.md) e la [seconda](mock-exam-2.md) simulazione, è quanto di più vicino a una verifica di preparazione offra questo repository. Domande originali scritte sulla base del [blueprint](README.md#competenze-valutate) pubblico; non sono item dell'esame reale, che è coperto da un accordo di riservatezza.

**Come svolgerlo.** 15 domande, 30 minuti, a libri chiusi: niente appunti, niente documentazione, niente Claude. Diverse domande ruotano attorno ai compromessi tra costo e latenza, che pesano davvero in questa prova. Al termine correggi con le [soluzioni](#answer-key-soluzioni) e la [tabella di preparazione](#interpretare-il-punteggio).

> [!TIP]
> Bloccato su una domanda dopo averla corretta? I [prompt per studiare con Claude](../guide/prompts.md) ne includono uno per analizzare una domanda sbagliata e uno per esercitarsi su un intero dominio.

---

## Domande

**1.** Una richiesta fallisce con un errore di autenticazione dopo aver funzionato per mesi. Qual è la causa più probabile?

- A. Un guasto transitorio del servizio
- B. Il prompt è diventato troppo lungo
- C. Una credenziale scaduta, ruotata o che ha perso i suoi permessi
- D. Il modello è stato deprecato

**2.** A cosa serve propagare un identificatore di richiesta attraverso un'integrazione?

- A. Permette di ricondurre una specifica risposta alla richiesta che l'ha prodotta
- B. Riduce il costo in token
- C. Migliora l'accuratezza del modello
- D. È richiesto dall'API

**3.** Un'integrazione deve gestire una risposta che si interrompe presto perché il modello ha chiamato un tool. Cosa fa l'applicazione subito dopo?

- A. La tratta come un errore e riprova
- B. Restituisce il testo parziale all'utente
- C. Aumenta il limite di token in output
- D. Esegue il tool e ne restituisce il risultato così il modello può continuare

**4.** Qual è il motivo più forte per mettere una coda tra un'applicazione e il modello?

- A. Rende le risposte più accurate
- B. Assorbe i picchi così il carico resta entro i rate limit senza perdere lavoro
- C. Riduce il numero di token
- D. Elimina la necessità dei retry

**5.** Una risposta arriva ben formata ma semanticamente sbagliata rispetto all'input. Da dove deve partire l'indagine?

- A. Dal livello di trasporto
- B. Dal prompt e dal contesto esatto fornito per quell'input
- C. Dalla configurazione dei rate limit
- D. Dal limite di token in output

**6.** Qual è la conseguenza pratica di scegliere un modello con una context window molto più grande di quanto serva al compito?

- A. Migliore accuratezza su ogni compito
- B. Meno errori di rate limit
- C. Output strutturato più affidabile
- D. Costo e latenza di cui il compito non ha bisogno

**7.** Come dovrebbe decidere un team quando spostare un compito su un modello più piccolo?

- A. Quando le misurazioni mostrano che il modello più piccolo raggiunge la soglia di qualità dichiarata per il compito
- B. Quando il budget viene superato
- C. Quando il compito diventa ad alto volume
- D. Quando la latenza diventa motivo di lamentele

**8.** Un agente attivo da molto tempo deve ricordare una decisione presa venti passi prima. Qual è il meccanismo corretto?

- A. Contare sul fatto che la context window la conservi
- B. Aumentare la temperature
- C. Scriverla in uno stato esplicito che viene portato avanti indipendentemente dalla compattazione
- D. Riavviare periodicamente l'agente

**9.** Cosa distingue in pratica un workflow da un agente?

- A. I workflow sono più brevi
- B. Gli agenti non possono usare tool
- C. I workflow non possono chiamare il modello
- D. In un workflow il flusso di controllo è fissato in anticipo; in un agente è il modello a scegliere il passo successivo

**10.** Un prompt contiene un'istruzione che contraddice un esempio presente nello stesso prompt. Qual è l'esito probabile?

- A. Vince sempre l'istruzione
- B. Vince sempre l'esempio
- C. Il comportamento diventa imprevedibile tra i due
- D. La richiesta viene rifiutata

**11.** Qual è l'effetto di mettere l'istruzione più importante a metà di un prompt molto lungo?

- A. Nessuno, la posizione è irrilevante
- B. È più probabile che venga trascurata rispetto a se fosse all'inizio o alla fine
- C. Viene seguita più fedelmente
- D. Provoca un errore

**12.** Quando un tool dovrebbe restituire un identificatore invece dell'oggetto completo?

- A. Quando l'oggetto è grande e al modello serve solo per fare una chiamata successiva
- B. Mai, il modello ha bisogno dell'oggetto completo
- C. Sempre, per ridurre i costi
- D. Solo per le operazioni di scrittura

**13.** Viene aggiunto un server MCP e il tasso di successo dell'agente cala. Cosa va controllato per primo?

- A. Se i nuovi tool si sovrappongono a quelli esistenti e hanno descrizioni distinguibili
- B. L'uptime del server
- C. La versione del modello
- D. La latenza di rete

**14.** L'output di un modello verrà renderizzato direttamente in una pagina web. Cosa deve fare l'applicazione?

- A. Niente, l'output del modello è sicuro
- B. Trattare l'output come non attendibile ed eseguirne l'escape o la sanificazione prima del rendering
- C. Chiedere al modello di non produrre markup
- D. Usare un modello più grande

**15.** Da cosa protegge una suite di regressione che una valutazione una tantum non copre?

- A. Risposte lente
- B. Rate limit
- C. Una modifica che migliora il comportamento desiderato rompendo silenziosamente qualcos'altro
- D. Aumenti di costo

---

## Answer key (soluzioni)

| # | Risposta | Dominio | Perché |
| :---: | --- | --- | --- |
| 1 | C | Applications and Integration | Gli errori di autenticazione puntano alla credenziale e non al payload. Un guasto transitorio (A) si presenta diversamente, e né la lunghezza del prompt (B) né la deprecazione (D) producono un errore di autenticazione |
| 2 | A | Applications and Integration | La correlazione esiste per la tracciabilità, da cui dipende il debugging di lavoro asincrono o in batch. Non influisce su costo (B) o accuratezza (C), ed è una pratica di design e non un requisito (D) |
| 3 | D | Applications and Integration | Un'interruzione per tool use è un passaggio di consegne, e il loop prosegue una volta restituito il risultato. Riprovare (A) ripete la richiesta, restituire il testo parziale (B) scarta il lavoro, e il limite di token (C) non c'entra |
| 4 | B | Applications and Integration | Una coda livella la domanda verso una dipendenza soggetta a rate limit. Non cambia l'accuratezza (A) né il numero di token (C), e i retry restano necessari (D) |
| 5 | B | Applications and Integration | Una risposta ben formata ma sbagliata indica cosa è stato detto al modello, non come è stato consegnato. Trasporto (A), limiti (C) e tetti di output (D) producono guasti di consegna e non di significato |
| 6 | D | Model Selection and Optimization | La capacità inutilizzata si paga in costo e tempo. Una finestra più grande di per sé non migliora l'accuratezza (A), non riduce i rate limit (B) né rende la struttura più affidabile (C) |
| 7 | A | Model Selection and Optimization | La decisione si basa sulle evidenze rispetto a una soglia definita. Budget (B), volume (C) e latenza (D) spingono a valutare, ma non dimostrano che la qualità regga |
| 8 | C | Agents and Workflows | Lo stato duraturo deve essere esplicito, perché il contesto è finito e la compattazione perde informazioni. Contare sulla finestra (A) fallisce sulla lunga distanza, la temperature (B) non c'entra, e riavviare (D) perde la decisione |
| 9 | D | Agents and Workflows | Chi decide il passo successivo è la distinzione che conta. La lunghezza (A) è incidentale, gli agenti usano i tool (B), e i workflow chiamano il modello (C) |
| 10 | C | Prompt and Context Engineering | Segnali contraddittori producono un comportamento incoerente e non una precedenza definita. Né l'istruzione (A) né l'esempio (B) vincono in modo affidabile, e la richiesta non viene rifiutata (D) |
| 11 | B | Prompt and Context Engineering | Il materiale ai margini di un input lungo riceve attenzione in modo più affidabile di quello sepolto nel mezzo. La posizione non è neutra (A) né vantaggiosa qui (C), e non provoca errori (D) |
| 12 | A | Tools and MCPs | Restituire un riferimento libera contesto quando il payload serve solo per una chiamata successiva. Restituire sempre tutto (B) o niente (C) ignora il compito, e la regola non riguarda le scritture (D) |
| 13 | A | Tools and MCPs | Un nuovo insieme di tool degrada più spesso la selezione per sovrapposizione e descrizioni poco chiare. Uptime (B) e latenza (D) si manifestano come errori o lentezza, e il modello non è cambiato (C) |
| 14 | B | Security and Safety | Tutto ciò che viene renderizzato in una pagina va sottoposto a escape indipendentemente dalla fonte, perché l'output può essere influenzato dall'input. Presumere che sia sicuro (A) e istruire il modello (C) non sono controlli, e la dimensione del modello (D) è irrilevante |
| 15 | C | Eval, Testing, and Debugging | Le regressioni sono silenziose per definizione e si intercettano testando di continuo ciò che non deve rompersi. Latenza (A), limiti (B) e costo (D) sono segnali operativi e non di correttezza |

## Interpretare il punteggio

| Punteggio | Lettura |
| --- | --- |
| Da 13 a 15 | Tranquillo. Rivedi ciò che hai sbagliato e prenota l'esame |
| Da 10 a 12 | Ci sei quasi. Lavora sui domini in cui hai perso punti, poi riprendi gli [appunti di studio](notes.md) |
| Da 7 a 9 | Serve altro studio. Torna alla [guida di studio](README.md) e ai corsi di preparazione prima di metterti alla prova |
| 6 o meno | Riparti dal blueprint e dalla guida ufficiale all'esame; non stai ancora leggendo le domande nel modo in cui l'esame le intende |

Questa scala è un ausilio allo studio, non un predittore. L'esame reale riporta un punteggio scalato da 100 a 1.000, con 720 per superarlo, e attinge da un insieme di item molto più ampio.

Conta gli errori per dominio usando le soluzioni qui sopra; due o più errori nello stesso dominio lo indicano come il tuo prossimo obiettivo di studio, esattamente come farebbe la ripartizione percentuale delle risposte corrette nel report del punteggio reale.

---

Scritto dal maintainer per l'autovalutazione. [Guida di studio](README.md) · [Appunti di studio](notes.md) · [Simulazione 1](mock-exam-1.md) · [Simulazione 2](mock-exam-2.md) · [Domande di pratica](practice-questions.md) · [Indice del repository](../README.md)
