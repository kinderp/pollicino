# UC-388 — Open day scolastici: code aggregate e disponibilità informativa offline

**Stato (11 dicembre 2026):** proposta documentale, non implementata né testata. Difficoltà media. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema, attori e scenario messinese

Durante una giornata di orientamento, tre laboratori possono avere affluenza diversa e connettività intermittente. Un pannello che mostra una coda vuota perché l'ultimo messaggio è vecchio è fuorviante. Vogliamo trasportare conteggi aggregati e informazioni di qualità, non tracciare visitatori o promettere tempi di attesa. Primo scenario: tre postazioni simulate a Milazzo, poi checkpoint autorizzati a Venetico e Rometta durante eventi scolastici distinti. Operatori adulti, contatori manuali, pannello locale, collector, 4–6 relay volontari. I relay conservano messaggi e li inoltrano alla successiva occasione (store-and-forward), senza garantire un collegamento diretto tra comuni.

## Perché PollicinoNet e bearer

Pochi conteggi per finestra temporale sono più adatti al canale scarso dei log individuali. DISCOVERY può portare coordinate opache, versione e avvisi di aggiornamento; EXACT conserva riepiloghi autentici dopo risoluzione e verifica del manifest. SEMANTIC può spiegare lo stato a schermo, senza trasformarlo in dato autorevole. LoRa per riepiloghi piccoli entro budget; BLE per passaggio vicino al pannello; Wi-Fi/Internet o USB per registri aggregati completi. Nessuna modifica al PHY.

## Modello minimo e esempio

Record per sportello, evento, epoca, finestra, conteggio iniziale e finale, ingressi, uscite (serviti oppure rinunce, senza identità), stato di completezza, fonte, revisione e intervallo temporale di osservazione. Esempio artificiale: 5 in attesa + 12 ingressi - 9 serviti - 2 rinunce = 6 in attesa. Se manca il conteggio delle rinunce, il risultato non è verificato; un riconteggio indipendente può fornire una nuova base, non riparare arbitrariamente la storia. Non sottrarre lo stesso evento due volte. Una coda di 6 non permette da sola di stimare i minuti di attesa: servizio parallelo, variabilità e priorità possono cambiare. Mostrare data/ora della rilevazione e freschezza, oppure UNKNOWN/STALE; non sommare conteggi dello stesso sportello in finestre sovrapposte.

## Software subito (proposta)

Tre sportelli virtuali, 24 finestre, contatori sintetici, rinunce, reset, duplicati, ritardi e riconteggi. Confrontare un pannello ingenuo che usa l'ultimo dato con un pannello che distingue COMPLETE, INCOMPLETE, STALE, CONFLICT. Oracolo: registro sintetico locale. PASS: nessun conteggio negativo o completo falso; duplicati senza effetto; nessuna finestra vecchia presentata come attuale; nessuna stima di attesa prodotta dalla sola lunghezza. Misurare completezza, età del dato e byte per aggiornamento; non sono risultati già ottenuti.

## Hardware e limiti

4–6 schede esistenti, due PC, gettoni o figurine, contatori manuali, due checkpoint autorizzati. Prima prova in aula con code di gettoni e riferimento indipendente; poi trasporto differito tra sedi durante normali spostamenti, senza coinvolgere visitatori reali nella raccolta iniziale. Misurare solo consegne effettive e ritardi applicativi; confronto con registro locale e controllo senza relay. Nessuna funzione di sicurezza, accesso, gestione folle o smistamento in tempo reale. Eventuali applicazioni pubbliche richiedono validazione organizzativa indipendente.

## Privacy e sicurezza

Niente nominativi, ticket individuali, foto, percorsi o identificativi dei visitatori. Riepiloghi a granularità adeguata; sopprimere piccoli conteggi se identificanti. Autorizzazione dell'operatore, manifest autenticato, anti-replay per finestra e revisione, quote e scadenza, conservazione minima. Nessun sistema di sorveglianza o valutazione degli studenti.

## Novità

UC-194 e UC-382 trattano concessioni/prenotazioni e diritti, non la ricostruzione informativa di una coda fisica. UC-228 riguarda bias di ricezione, UC-153 freschezza degli aggiornamenti, UC-108 code di rete: qui il conteggio è una misura del servizio fisico e deve rispettare il bilancio ingressi/uscite. Non è un nuovo algoritmo radio. Applicabile anche a sportelli di riparazione e biblioteche, con le stesse cautele.
