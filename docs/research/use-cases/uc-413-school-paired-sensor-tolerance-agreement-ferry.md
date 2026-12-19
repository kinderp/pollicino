# UC-413 — IoT: accordo fra sensori e conteggi entro tolleranza

**Stato (19 dicembre 2026):** proposta documentale, nessuna implementazione o misura. Difficoltà media software, medio-alta metrologia. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema concreto
Due termometri possono avere correlazione perfetta, ma uno segnare sempre 2 °C in più. Correlazione e accordo non sono sinonimi. Per decidere se due strumenti sono intercambiabili in un preciso laboratorio didattico, occorre una soglia di scostamento stabilita prima dell'esperimento e coppie ottenute in condizioni comparabili. Esempio sintetico: A=[18,19,20], B=[20,21,22], r=1 ma tutte le differenze sono +2; con tolleranza didattica ±1 °C, 0/3 coppie rientrano nella soglia. Nessuna certificazione.

## Attori e perché PollicinoNet
Docenti, due sensori co-localizzati per postazione, riferimento indipendente ove necessario, logger accoppiato, collector e relay scolastici. Milazzo e Venetico possono ripetere lo stesso protocollo in aula, Rometta può raccogliere i riepiloghi tramite studenti volontari store-and-forward, senza copertura diretta presunta. Invece delle serie raw, piccoli record conservano i risultati sufficienti alla domanda fissata. DISCOVERY per trovare profilo e manifest; EXACT per ricostruire il record o i dati raw richiesti; SEMANTIC per spiegazioni, non prova metrologica.

## Record proposto e bearer
Per ogni insieme di coppie disgiunto: ID campagna, profilo (unità, tolleranza inclusiva t, orientamento d=B-A, condizioni di confronto, criteri pairing e calibrazione), ID blocco, n attese, n valide, n mancanti/non ammesse, n entro soglia, n sotto -t, n sopra +t, somma d, somma d², riferimenti evidenza. Sommare contatori e momenti solo su blocchi disgiunti, compatibili e verificati. Non sommare due volte le repliche; overlap non risolvibile -> richiesta evidenza. Con n>0 calcolare media d e quota entro soglia; con n>1 anche deviazione standard campionaria. Usare fixed point dichiarato, accumuli dimensionati; nessuna inferenza sulla popolazione senza studio. I momenti da soli non determinano il numero di coppie entro una soglia arbitraria; se cambia t recuperare dati o riepilogo appropriato. Assenza di dati non è accordo. LoRa: record compatti o riferimento se oltre budget; BLE/Wi-Fi: serie e grafici; Internet opzionale; USB/trasporto fisico: riferimento e log.

## Software subito
24 fixture deterministiche con offset, rumore, soglia esatta, scambio A/B, coppie mancanti, unità incompatibili, duplicati, overlap e n=0/1. Confrontare contatori e somme con oracolo centralizzato su interi scalati; conteggi sotto/entro/sopra sommano a n valide. Confrontare byte reali della codifica inclusi manifest e fallback contro raw+compressione classica. PASS: conteggi identici, nessuna falsa ammissione di coppia, nessun cambio soglia senza evidenza, nessun dato mancante imputato come successo. Grafico differenza vs media richiede dati aggiuntivi, non è ricostruito dai soli momenti. Limiti di accordo statistici non sono una certificazione né equivalgono alla tolleranza prestabilita.

## Hardware
3–5 schede LoRa, due coppie di sonde, supporto comune, logger e strumento di riferimento; ripetere in condizioni ordinarie stabili e documentate; registrare sincronizzazione, durata, incertezza e scostamenti. Nessun uso sanitario, industriale o regolazione automatica; nessuna precisione o prestazione radio dichiarata prima delle misure.

## Privacy e sicurezza
Solo misure ambientali di banco e ID dispositivo di campagna, no persone, no GPS; profili e manifest autenticati come requisito da validare, con limiti ai record, rifiuto di profili incompatibili e accesso ai raw limitato. Conservare i dati necessari alla verifica, non traiettorie.

## Novità
UC-031/166 trattano provenienza e calibrazione, UC-386 la revisione storica dopo fuori tolleranza, UC-410 i momenti di covarianza. Questo caso introduce una domanda applicativa diversa: conteggi esatti di coppie entro/fuori una soglia fissata, con denominatore e differenze orientate; è una specializzazione concreta della ricerca sui riepiloghi, non un nuovo metodo statistico generale.
Riferimento: [NIST, Bland-Altman plot](https://itl.nist.gov/div898/software/dataplot/refman1/auxillar/blandalt.htm) distingue differenze e medie su coppie; la proposta non pretende di ricostruire l'intero grafico.

[Catalogo](CATALOG.md) · [Indice 19 dicembre](INDEX-2026-12-19.md).
