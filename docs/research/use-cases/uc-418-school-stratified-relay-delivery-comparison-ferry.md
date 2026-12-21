# UC-418 — Rete scolastica: confronti di consegna stratificati e paradosso di Simpson

**Stato (21 dicembre 2026):** proposta documentale, non implementata né collaudata. Difficoltà media software, medio-alta per disegno sperimentale fisico. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema, attori e scenario Messina
Due politiche applicative di inoltro A e B possono avere risultati globali ingannevoli se vengono sperimentate in proporzioni diverse in condizioni facili e difficili. Anche una politica migliore in ciascuna condizione potrebbe sembrare peggiore nell'aggregato. Prima di scegliere la politica per le schede degli studenti, vogliamo rendere questo errore visibile.

Esempio **interamente fittizio**, consegne applicative entro una scadenza fissata, non PDR radio:

| Condizione | A | B |
|---|---:|---:|
| Contatto lungo (scenario facile) | 9/10 = 90% | 80/100 = 80% |
| Contatto breve (scenario difficile) | 20/100 = 20% | 1/10 = 10% |
| Aggregato ingenuo | 29/110 = 26,36% | 81/110 = 73,64% |
| Standardizzato con pesi 50%/50% | 55% | 45% |

Il risultato standardizzato dipende dai pesi scelti; non è una stima della copertura né una conclusione causale. Il fenomeno è noto come paradosso di Simpson (riferimento: https://plato.stanford.edu/entries/paradox-simpson/).

Docente coordinatore, due checkpoint fissi, collector indipendente, sorgente e destinatario, 4–8 board. Prima banco a Milazzo, poi checkpoint autorizzati a Venetico e Rometta con relay volontari che conservano e inoltrano le capsule durante incontri successivi. Nessun collegamento diretto fra comuni presupposto.

## Perché PollicinoNet e bearer
I relay possono portare conteggi e manifest in ritardo, separatamente dai log. DISCOVERY per ID campagna/strato; EXACT per riepiloghi e log verificati; SEMANTIC per spiegare, non certificare prestazioni. LoRa per piccoli conteggi o riferimenti entro budget esistente; BLE/Wi-Fi per log e manifest; Internet opzionale dopo la prova; USB/trasporto fisico per archivi. Nessuna nuova capacità radio assunta.

## Profilo candidato
Prima dell'esecuzione fissare unità (oggetto di prova, non pacchetto), scadenza, definizione di successo (ricevuta applicativa verificata entro scadenza), strati basati su condizioni assegnate ex ante e non su esiti, politica, pesi comuni e criteri di esclusione. Una replica con stesso trial_id non è un nuovo tentativo. Per ogni blocco disgiunto: planned, success, confirmed_failure, unknown con somma uguale a planned, profilo, strato, policy, blocco e hash. Un log assente non è una mancata consegna. Per uno strato con N>0 usare intervallo [success/N,(success+unknown)/N]; combinare gli intervalli con gli stessi pesi non negativi che sommano a uno. Strato senza dati con peso positivo: risultato non qualificato o intervallo esplicito [0,1], mai imputazione silenziosa. Non sommare blocchi sovrapposti senza risolverli. Conservare sia aggregato grezzo sia standardizzato, composizione e denominatori. Evitare graduatorie di persone.

## Test software proposto
24 fixture, incluse inversioni, assenza di inversione, pesi diversi, strato vuoto, duplicati, overlap, log persi, revisioni e consegne tardive. Oracolo centralizzato su record sintetici. PASS: contatori e limiti identici all'oracolo, esempio sopra riprodotto, nessuna classifica conclusiva se l'incertezza non permette un ordine. Nessun test eseguito.

## Hardware e misure
4–8 schede esistenti, due PC, finestre assegnate e riferimento temporale verificato; alternare o randomizzare A/B a parità di budget, oggetti e condizioni quando possibile. Usare contatti brevi/lunghi controllati senza seguire persone; evitare contemporaneità interferente fra bracci, registrare confondenti e dipendenza fra osservazioni. Misurare consegne, byte effettivi, ritardi, mancanti per strato; preregistrare replicazioni e analisi. Non inferire causalità o affidabilità fisica dai soli conteggi. Nessun rilievo eseguito.

## Privacy e sicurezza
ID di prova effimeri, nessun GPS o tragitto, niente strati per identità degli studenti; manifest autenticati come requisito da verificare, limite di conservazione, aggregati di gruppo sufficientemente ampi e autorizzati. Regole radio e profili hardware esistenti rispettati.

## Anti-duplicati
UC-178 tratta completezza dei denominatori; UC-183 compara politiche con prove appaiate; UC-228 bias del campionamento delle osservazioni dovuto alla rete; UC-275 valore marginale di LoRa. Questo caso isola l'inversione nell'aggregazione fra condizioni e il confronto con pesi comuni predefiniti, senza sostituire i precedenti.
