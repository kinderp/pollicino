# UC-445 — Rete scolastica: scambio incrociato delle schede fra postazioni

**Stato (30 dicembre 2026):** proposta documentale, non implementata né collaudata. Difficoltà media software, medio-alta per disegno fisico. PHY LoRa congelato, MAC, firmware e driver invariati. [Indice](INDEX-2026-12-30.md) · [Catalogo](CATALOG.md).

## Problema e valore
Una scheda assegnata al checkpoint X riceve meno capsule della scheda di Y. Non sappiamo se dipenda dalla postazione, dall'unità hardware o dalla loro interazione. Prima di acquistare molte schede o sostituire un relay, proviamo entrambe le unità in entrambe le postazioni, con un riferimento fisso. Non diagnostichiamo un guasto da una sola prova.

Esempio puramente sintetico (20 tentativi verificati per cella):
| Ricevitore | X | Y |
|---|---:|---:|
| A | 12/20 | 18/20 |
| B | 10/20 | 16/20 |

Nel modello i due ricevitori guadagnano 30 punti percentuali spostandosi in Y; A supera B di 10 punti in entrambe le sedi. Se le differenze fra schede cambiano segno o entità, occorre riportare l'interazione anziché un verdetto unico. Non sono PDR misurati.

## Attori e scenario Messina
Docente, due postazioni fisse autorizzate nello stesso istituto a Milazzo, trasmettitore di riferimento, due ricevitori candidati identici per modello/revisione, ricevitore di controllo opzionale e collector. Replicare separatamente a Venetico o Rometta; non assumere un link fra comuni. Studenti volontari trasportano i riepiloghi e log fra checkpoint durante incontri disgiunti, senza misurare i loro percorsi.

## Perché PollicinoNet e bearer
Lo store-and-forward consente raccolta differita dei risultati. DISCOVERY per ID della campagna e disponibilità del log; EXACT per ledger dei tentativi, ricevute e manifest. LoRa per capsule di prova già ammesse dall'adapter e budget, BLE per piccoli riepiloghi se supportato, Wi-Fi/LAN per evidenze, Internet opzionale solo dopo il run, SD/USB o trasporto fisico per log completi. Nessun fallback nascosto durante il braccio LoRa; SEMANTIC non è prova di ricezione.

## Modello e protocollo candidato
Fissare prima ruoli, tempi, configurazione esistente, geometria e orientamento dei supporti, alimentazione, payload, intervalli e numero di tentativi. Un blocco contiene due periodi A@X/B@Y e A@Y/B@X; ripetere blocchi alternando o randomizzando l'ordine iniziale, con pause e controllo di stabilità, senza modificare il PHY. Isolare epoche e code (non spostare oggetti di test fra blocchi). Registrare run, block, period, board_code, station_code, config_hash, sent_sequence, received_sequence, application_acceptance, evidence_state, log_hash. Contare solo tentativi confermati dal sender; una lacuna del log RX non equivale a perdita. Riportare conteggi e denominatori per cella, limiti per ignoti, contrasti appaiati per blocco, interazione scheda×postazione; non trattare pacchetti correlati come repliche indipendenti. Nessuna causalità automatica: deriva nel tempo, antenna, cavi o software possono confondere.

## Software e criteri proposti
24 scenari deterministici con effetto di sede, scheda, interazione, drift temporale, periodi mancanti, duplicati e ricevute tardive. Oracolo sui ledger sintetici: conteggi esatti se completi, limiti validi altrimenti, blocchi incompleti segnalati; nessun esito imputato arbitrariamente. Confrontare assegnazione fissa e disegno incrociato sui medesimi dati artificiali. Non eseguito.

## Hardware e sicurezza
4–6 schede, due host, supporti fissi e sorgente di riferimento. Misurare trasmissioni effettivamente osservabili, RX, accettazione applicativa, eventuale RSSI/SNR se disponibile, byte e tempi. Annotare interruzioni e riferimenti ambientali; rispettare limiti radio locali, alimentazione e istruzioni di sicurezza. Non usare dati di terzi, GPS, nomi o graduatorie di studenti; codici di scheda temporanei, evidenze autenticate, retention breve. Nessuna conclusione sulla copertura prima di misure ripetute.

## Distinzione
UC-196 confronta ricevitori senza scambio sistematico; UC-211/271/283/310/313/334 isolano singoli fattori fisici; UC-263 ripetibilità ambientale; UC-418 stratifica politiche. Qui si incrociano unità e sedi per evitare il confondimento dell'assegnazione fissa. Riferimento metodologico: NIST, https://www.itl.nist.gov/div898/handbook/pri/section3/pri332.htm (blocco e randomizzazione).
