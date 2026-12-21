# UC-420 — IoT scolastico: durata massima di un superamento continuo della soglia

**Stato (21 dicembre 2026):** proposta documentale, non implementata né testata. Difficoltà media software, medio-alta per validazione delle misure. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema, attori e scenario
Per un esperimento termico su un contenitore didattico vuoto, sapere quanti campioni superano una soglia non dice se il superamento è durato ininterrottamente. Un logger divide le osservazioni in blocchi e i relay li consegnano in ritardo. La sequenza A=[0,1,1], B=[1,1,0] contiene quattro campioni consecutivi classificati sopra soglia; ciascun blocco separatamente ne contiene al massimo due. La sequenza [1,0,1,0,1,1] ha ugualmente quattro campioni sopra soglia ma il massimo continuo è due. Dati sintetici: 1=supera, 0=non supera, ?=sconosciuto.

Docenti, logger, due sonde, collector, osservatore di riferimento, 3–5 board in laboratori autorizzati a Milazzo, Rometta e, in futuro, nei Peloritani. Ogni flusso di sensore resta separato; i relay volontari portano riepiloghi fra incontri disgiunti, senza presumere copertura radio fra comuni. Applicabile a vibrazioni, luce, bagnatura o condizioni di funzionamento di Romeo, non a decisioni operative di sicurezza, alimenti o salute.

## Perché PollicinoNet e bearer
Un piccolo riassunto può rispondere alla domanda senza inviare ogni misura. DISCOVERY per profilo e disponibilità del blocco; EXACT per integrità dei riepiloghi e raw quando richiesti; SEMANTIC per grafici e spiegazioni. LoRa per capsule compatibili con adapter e budget; BLE per logger, Wi-Fi/Internet/USB per raw e audit, trasporto fisico per dataset. L'esattezza del risultato discreto non implica ricostruzione bit-perfect dei dati.

## Riepilogo ricomponibile
Congelare soglia, operatore (> oppure >=), unità, sensore/epoca, cadenza e semantica dei campioni, politica di qualità. Per blocchi contigui disgiunti memorizzare lunghezza n, conteggio sopra/sotto/ignoto, prefisso di 1, suffisso di 1 e massimo run di 1. Per due blocchi adiacenti L,R: massimo = max(L.max,R.max,L.suffix+R.prefix); prefisso = L.prefix se L.prefix < L.n, altrimenti L.n+R.prefix; suffisso simmetrico. Per blocchi vuoti usare identità n=0 e contatori zero. Trattare ? come 0 per il limite inferiore, come 1 per quello superiore, mantenendo due terne; ciò delimita il massimo compatibile con le osservazioni discrete. Un buco noto di k campioni entra come k ignoti, non come campioni asciutti o bassi. Un buco di lunghezza ignota blocca l'aggregazione qualificata. Esempio [1,1,?,1,0] produce limiti [2,4] campioni. Duplicati esatti idempotenti per ID di blocco; sovrapposizioni e versioni incompatibili richiedono risoluzione; ordine di arrivo irrilevante, ordine dei campioni essenziale. La durata in secondi può essere attribuita solo con un modello esplicito di celle temporali di campionamento; nessuna affermazione di continuità del segnale analogico tra misure.

## Test software proposto
24 fixture più enumerazione esaustiva delle sequenze ternarie brevi e delle partizioni, confronto con scansione centralizzata e completamenti possibili per gli ignoti. Testare associatività su blocchi contigui, lacune, duplicati, revisioni, conflitti, cadenze incompatibili e ordine invertito. PASS: limiti esatti nel modello discreto, nessuna fusione non qualificata. Confrontare byte codificati inclusi metadata con serie originale e compressione lossless tradizionale. Nessun test eseguito.

## Hardware e misure
3–5 board, logger, sonda di temperatura/luminosità in banco innocuo, riferimento indipendente e PC; acquisizione locale completa, segmenti ritardati tramite relay, confrontare intervalli e conteggi con il log. Misurare cadenza, lacune, byte, ritardi e completezza reale. Non inferire superamenti fisici continui o allarmi da un modello campionato. Nessun rilievo eseguito.

## Privacy e sicurezza
Nessun dato personale, niente profili di presenza, ID sensore di campagna, dati e soglie dimostrativi, manifest autenticati come requisito da validare e limiti di retention. Nessuna azione automatica.

## Anti-duplicati
UC-131 ripara intervalli mancanti; UC-341 durata totale ON/OFF da transizioni; UC-389 tempo totale di bagnatura e soglia; UC-395 massimo della media mobile ai confini dei segmenti; UC-398 media temporale. Qui la domanda è il massimo run consecutivo, con riepiloghi di prefisso/suffisso e limiti per campioni ignoti, non durata cumulata o media.
