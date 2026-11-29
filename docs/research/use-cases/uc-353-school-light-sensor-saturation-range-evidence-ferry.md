# UC-353 — IoT: illuminamento fuori scala e cambio di sensibilità del sensore

**Stato:** proposta documentale del 29 novembre 2026, non implementata né testata. Difficoltà media. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema e attori
Un sensore didattico di luce può restituire lo stesso valore massimo a due illuminamenti molto diversi; un cambio di guadagno o tempo di integrazione può modificare la scala numerica. Una media che tratta quei massimi come valori esatti è fuorviante. Due laboratori a Milazzo e Venetico possono studiare il fenomeno con lampade ordinarie da banco, sensori e luxmetro di riferimento. Docenti, logger, relay studenti, collector e revisore; eventuale checkpoint di Rometta per scambiare riepiloghi anche in differita. Nessun collegamento intercomunale presunto.

## Perché PollicinoNet e bearer
Il logger registra la qualità insieme alla misura. LoRa porta un piccolo report di valori validi, saturi e mancanti; altri bearer trasportano serie e configurazioni. DISCOVERY: finestra e profilo disponibile. EXACT: letture raw, configurazione, calibrazione e qualità legate a una versione. SEMANTIC: «fuori scala», «valore valido», «confronto inconcludente».
- LoRa: stati e riepiloghi compatti nei limiti dell'adapter esistente.
- BLE: letture e profilo locale; Wi-Fi/Internet: dati raw e report; USB/trasporto fisico: logger o dataset autorizzati.

Schema logico LightSample={station, epoch, sample_id, observation_interval, raw_channels, gain, integration_time, config_epoch, conversion_ready, range_profile, calibration_id, unit, quality, value?, lower_bound?, upper_bound?, evidence_hash}. Stati VALID, SATURATED, BELOW_RANGE, TRANSITION, UNKNOWN. Un valore saturo non è un valore fisico esatto. Un limite inferiore è utilizzabile solo se il profilo del sensore e la calibrazione dimostrano una relazione monotona e il limite è valido in quelle condizioni; altrimenti nessun bound numerico. Sensori multicanale possono avere saturazione di un solo canale e lux derivati non interpretabili. Una conversione avviata prima del cambio di scala non va interpretata col nuovo profilo. Attendere una nuova conversione completa e non sostituire il campione storico con una lettura successiva. Conservare i conteggi validi/saturi/mancanti separati. Una media dei soli campioni validi va etichettata come tale; niente media dell'intera finestra se non supportata. Se si adottano limiti validi, riportare intervalli, anche senza limite superiore.

## Software immediato — proposto
Tre profili sintetici, 120 osservazioni con riferimento noto, clipping, gain switch, conversione incompleta, duplicati, arrivi tardivi e configurazioni mancanti. Confrontare conversione ingenua e gate consapevole della scala. PASS: nessuna saturazione trattata come misura esatta, nessun campione interpretato con epoch errato, nessun bound inventato, conteggi coerenti e stime limitate coerenti con il riferimento sintetico. Metriche: errori di classificazione di qualità, copertura dei campioni validi, byte applicativi, revisione di report dopo dati tardivi.

## Hardware, privacy e sicurezza
3–4 schede, due sensori di luce con range selezionabile, luxmetro di riferimento adeguato, lampada didattica a bassa potenza e geometria fissa. Provare livelli entro normali condizioni di utilizzo, cambiare sensibilità localmente su profili documentati, confrontare con riferimento e conservare separatamente log di rete. Nessun laser, osservazione diretta del sole, sorgente intensa o intervento sulla rete elettrica. Non inferire occupazione o abitudini: solo banco scolastico controllato, niente monitoraggio domestico, pseudonimi di stazione, autenticazione, quote e conservazione limitata. Nessuna certificazione di illuminamento degli ambienti o accuratezza dichiarata prima delle prove.

## Differenza e fonte
UC-031/166 trattano calibrazione; UC-074 modifica politica di campionamento; UC-290 riguarda confrontabilità del cielo notturno; UC-131 recupera campioni mancanti. UC-353 riguarda **censura per saturazione e cambio di range**: il dato c'è ma non rappresenta necessariamente un valore misurabile. Esempio di sensore con gain/integrazione selezionabili: https://learn.adafruit.com/adafruit-tsl2591/wiring-and-test ; profilo e limiti reali vanno verificati per il dispositivo scelto.
