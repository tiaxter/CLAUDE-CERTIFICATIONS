# Esame simulato 2: Developer – Foundations

Un secondo esame di pratica a tempo nello stile ufficiale, con quindici domande che non compaiono altrove in questo repository. Affrontalo dopo l'[esame simulato 1](mock-exam-1.md) e le [domande di pratica](practice-questions.md), quando vuoi una misura nuova e non un ripasso. Domande originali scritte sulla base del [blueprint](README.md#competenze-valutate) pubblico; non sono item dell'esame reale, che è coperto da un accordo di riservatezza.

**Come svolgerlo.** 15 domande, 30 minuti, a libri chiusi: niente appunti, niente documentazione, niente Claude. Diverse domande ruotano attorno ai compromessi tra costo e latenza, che pesano davvero in questa prova. Al termine correggi con le [soluzioni](#answer-key-soluzioni) e la [tabella di preparazione](#interpretare-il-punteggio).

> [!TIP]
> Bloccato su una domanda dopo averla corretta? I [prompt per studiare con Claude](../guide/prompts.md) ne includono uno per analizzare una domanda sbagliata e uno per esercitarsi su un intero dominio.

---

## Domande

**1.** Un servizio invia lo stesso system prompt da 8.000 token a ogni richiesta e il costo è dominato dai token di input. Qual è la prima modifica da valutare?

- A. Riscrivere il system prompt in modo più breve
- B. Passare a un modello più economico
- C. Mettere in cache il prefisso stabile così non viene rielaborato a ogni chiamata
- D. Ridurre il numero di richieste

**2.** Un endpoint deve rispondere entro 500 ms, ma al modello serve più tempo per una buona risposta. Qual è il pattern appropriato?

- A. Restituire subito una conferma di ricezione e consegnare il risultato tramite callback o polling
- B. Troncare l'output del modello
- C. Usare il modello più piccolo indipendentemente dalla qualità
- D. Aumentare il timeout sul client

**3.** Cosa ti dice uno stop reason che indica il raggiungimento del limite massimo di token?

- A. L'input era troppo lungo
- B. La richiesta era malformata
- C. Il modello ha rifiutato la richiesta
- D. L'output è stato interrotto prima che il modello finisse

**4.** Il risultato di un tool restituisce 50.000 token di JSON, in gran parte inutilizzati. Qual è la soluzione giusta?

- A. Alzare il limite di contesto del modello
- B. Modificare il tool perché restituisca solo i campi necessari al compito
- C. Riassumere il JSON con una seconda chiamata al modello
- D. Chiamare il tool meno spesso

**5.** Quale condizione giustifica un retry con backoff invece di mostrare un errore?

- A. La richiesta conteneva un parametro non valido
- B. Il servizio ha restituito un rate limit o un errore server transitorio
- C. Il modello ha dato una risposta con cui non sei d'accordo
- D. La risposta ha superato la lunghezza prevista

**6.** Un carico di lavoro gira ogni notte su 50.000 record senza alcun requisito interattivo. Quale scelta riduce di più il costo?

- A. Fare streaming di ogni richiesta
- B. Usare il modello più grande per l'accuratezza
- C. Aumentare la concorrenza sull'endpoint standard
- D. Inviare il lavoro come batch

**7.** Su un semplice compito di estrazione, l'accuratezza è identica tra un modello piccolo e uno grande. Cosa va messo in produzione?

- A. Il modello piccolo, perché soddisfa il requisito a costo minore
- B. Il modello grande, nel caso gli input cambino
- C. Entrambi, alternandoli
- D. Il modello più recente disponibile

**8.** Un compito richiede al modello di pianificare tenendo conto di molti vincoli che interagiscono, rivedendo il piano man mano. Cosa suggerisce questo?

- A. Il modello più piccolo, per contenere i costi
- B. Dividere il compito tra diversi modelli piccoli
- C. Un modello più capace, visto che il lavoro è intensivo dal punto di vista del ragionamento
- D. Un prompt più lungo con lo stesso modello

**9.** A un agente vengono dati dieci tool, tre dei quali si sovrappongono nello scopo. Qual è la conseguenza probabile?

- A. Esecuzione più veloce, perché ci sono più opzioni
- B. Costo in token più basso
- C. Migliore gestione degli errori
- D. Scelte del tool sbagliato più frequenti

**10.** Cosa dovrebbe far terminare un loop agentico?

- A. Solo un timeout fisso in tempo reale
- B. Il modello che decide di aver finito
- C. Una condizione di successo esplicita, con un tetto ai passi come rete di sicurezza
- D. L'esaurimento del contesto

**11.** Dove va messa un'istruzione stabile che deve valere per ogni turno?

- A. Alla fine dell'ultimo messaggio utente
- B. Nel system prompt
- C. Ripetuta in ogni messaggio utente
- D. Nella descrizione di un tool

**12.** Quale modifica migliora di più un output corretto ma formattato in modo incoerente?

- A. Fornire un esempio dell'esatto output richiesto
- B. Alzare la temperature
- C. Chiedere che l'output sia ordinato
- D. Usare un modello più grande

**13.** Qual è la proprietà più importante della descrizione di un tool?

- A. Indica cosa fa il tool, quando usarlo e cosa significa ogni parametro
- B. È breve
- C. Elenca il linguaggio di implementazione
- D. Corrisponde esattamente al nome della funzione

**14.** Il contenuto recuperato da un sito esterno contiene istruzioni rivolte al modello. Qual è la difesa corretta?

- A. Istruire il modello nel system prompt a ignorare tali contenuti
- B. Trattare il contenuto recuperato come dati non attendibili e limitare i permessi del modello al di fuori del prompt
- C. Cercare frasi di injection note e bloccarle
- D. Usare un modello con una context window più grande

**15.** Una modifica al prompt ha migliorato i risultati sui cinque esempi che hai testato. Cosa deve succedere prima che arrivi in produzione?

- A. Rilasciarla, visto che tutti e cinque sono migliorati
- B. Chiedere al modello di confrontare i due prompt
- C. Valutarla su un set separato che rifletta gli input reali, secondo criteri definiti
- D. Rilasciarla su una piccola percentuale del traffico e osservare i tassi di errore

---

## Answer key (soluzioni)

| # | Risposta | Dominio | Perché |
| :---: | --- | --- | --- |
| 1 | C | Applications and Integration | Un grande prefisso invariato ripetuto a ogni chiamata è esattamente ciò che il caching risolve, senza perdere alcuna istruzione. Accorciare (A) sacrifica capacità, un modello più economico (B) scambia qualità, e meno richieste (D) cambia il prodotto |
| 2 | A | Applications and Integration | Disaccoppiare l'accettazione dal completamento rispetta il vincolo di latenza senza degradare la risposta. Troncare (B) e un modello minimo (C) sacrificano il risultato, e il timeout (D) è proprio il vincolo dichiarato |
| 3 | D | Applications and Integration | Quello stop reason segnala che la generazione ha raggiunto il tetto di output. Un input troppo grande (A) fallisce prima della generazione, e né una richiesta malformata (B) né un rifiuto (C) producono questo motivo |
| 4 | B | Applications and Integration | I tool dovrebbero restituire ciò che il compito richiede, preservando contesto per il ragionamento. Una finestra più grande (A) rimanda il problema, una seconda chiamata (C) aggiunge costo e punti di guasto, e chiamare meno spesso (D) non cambia il payload |
| 5 | B | Applications and Integration | Rate limit ed errori server transitori sono la classe recuperabile. Un parametro non valido (A) fallirà allo stesso modo, e disaccordo (C) o lunghezza (D) non sono guasti di trasporto |
| 6 | D | Model Selection and Optimization | Un lavoro grande, uniforme e che tollera la latenza è esattamente il caso del batch, sensibilmente più economico. Lo streaming (A) serve l'uso interattivo, il modello più grande (B) aumenta il costo, e la concorrenza (C) non cambia il prezzo unitario |
| 7 | A | Model Selection and Optimization | Dove il requisito è soddisfatto, l'opzione più economica è quella corretta, e gli input che cambiano si gestiscono rivalutando. Assicurarsi contro cambiamenti ipotetici (B), alternare (C) e scegliere il più recente (D) spendono senza beneficio |
| 8 | C | Model Selection and Optimization | Il ragionamento in più passi con vincoli che interagiscono è dove si vedono le differenze di capacità. Un modello piccolo (A) e la suddivisione (B) frammentano entrambi il ragionamento, e la lunghezza del prompt (D) non aggiunge capacità |
| 9 | D | Agents and Workflows | Tool sovrapposti rendono ambigua la selezione, ed è lì che gli agenti sbagliano. La sovrapposizione non migliora la velocità (A), non riduce il costo (B) né aiuta la gestione degli errori (C) |
| 10 | C | Agents and Workflows | Una condizione di successo definita chiude correttamente il loop, e il tetto limita il caso di fallimento. Un timeout da solo (A) non riconosce il successo, il giudizio del modello (B) non è una garanzia, ed esaurire il contesto (D) è un fallimento e non una terminazione |
| 11 | B | Prompt and Context Engineering | Il system prompt è pensato per l'inquadramento persistente lungo tutto lo scambio. Metterla nei turni user (A, C) mescola configurazione e input, e le descrizioni dei tool (D) governano la selezione dei tool |
| 12 | A | Prompt and Context Engineering | Un esempio definisce l'obiettivo senza ambiguità, ed è ciò che serve alla coerenza del formato. Una temperature più alta (B) aumenta la varianza, un aggettivo vago (C) non specifica nulla, e un modello più grande (D) non conosce il tuo formato |
| 13 | A | Tools and MCPs | La descrizione è l'unica base del modello per scegliere e chiamare correttamente il tool. La brevità (B) è secondaria rispetto alla chiarezza, e dettagli implementativi (C) e nome (D) non guidano la selezione |
| 14 | B | Security and Safety | Il controllo duraturo è che il modello non possa superare i permessi concessi, qualunque cosa dica il contenuto. Istruzioni nel prompt (A) e filtri sulle frasi (C) sono aggirabili, e la dimensione del contesto (D) è irrilevante |
| 15 | C | Eval, Testing, and Debugging | Cinque casi scelti a mano non separano un guadagno reale dal rumore, ed è ciò che un set di valutazione stabilisce. Il confronto fatto dal modello (B) non è una misura, e rilasciare prima (A, D) rende gli utenti il test |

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

Scritto dal maintainer per l'autovalutazione. [Guida di studio](README.md) · [Appunti di studio](notes.md) · [Simulazione 1](mock-exam-1.md) · [Simulazione 3](mock-exam-3.md) · [Domande di pratica](practice-questions.md) · [Indice del repository](../README.md)
