# UC-452 — IoT/DNATrace: stabilità della pesata sotto carico costante e recupero dello zero

**Stato (1 gennaio 2027):** proposta documentale, non implementata né collaudata. Difficoltà media software, medio-alta metrologia. PHY LoRa congelato, MAC, firmware e driver invariati. [Indice](INDEX-2027-01-01.md) · [Catalogo](CATALOG.md).

## Problema e scenario Messina
Un orto scolastico pesa un contenitore per stimare l'acqua persa; un laboratorio pesa un kit per controllare materiali. Una cella di carico può cambiare indicazione nel tempo anche a carico costante (creep) e recuperare lentamente lo zero dopo rimozione. Temperatura, alimentazione, montaggio e assestamento possono confondere il risultato. Non dedurre perdita di acqua, sottrazione di oggetti o variazione di massa da una sola lettura.

Esempio inventato: carico di riferimento stabile di 500 g, indicazione 500 g al minuto 1 e 497 g al minuto 30: differenza -3 g. Prima del carico lo zero è 0 g, subito dopo scarico -2 g, dopo attesa -0,5 g. Sono indicazioni fittizie, non specifiche di una cella reale; la causa non è identificata dalla sola differenza.
Attori: docenti, banco con cella di carico e logger, massa inerte di riferimento, termometro, revisore, collector e relay scolastici. Milazzo e Venetico possono replicare il metodo, Rometta ricevere i riepiloghi tramite studenti volontari.

## Perché PollicinoNet e bearer
Trasportare pochi punti di controllo, qualità e profilo, recuperando la curva solo quando necessaria. LoRa: identificatori, valori compatti e stato; BLE: diagnostica locale; Wi-Fi/Internet/SD/USB e trasporto fisico: serie complete e riferimento. DISCOVERY trova trial e profilo; EXACT lega campioni e calibrazione a hash completi; SEMANTIC spiega un sospetto, non autorizza correzioni o azioni. DNA può indicare idoneità didattica dello strumento, DNATrace la sua storia autorizzata, non inferire responsabilità individuali.

## Contratto
Trial=(id, device, mount, load_ref, load_position, tare, calibration_hash, protocol_hash, temperature_range, supply_profile, phase_windows, time_quality). Reading=(trial, phase, elapsed, value, unit, quality, revision). Fasi: ZERO_BEFORE, LOAD_HOLD, UNLOAD_RECOVERY, con orari relativi fissati prima della prova; niente auto-tara nascosta. Summary=(trial, phase, early_id, late_id, difference, n_expected, n_valid, quality, manifest_ref). Per confronto usare stessi tempi e stesso protocollo; dati tardivi correggono una revisione, non sono nuove prove. Se endpoint mancante, fuori finestra o carico modificato, stato INCOMPLETE/NOT_COMPARABLE; niente interpolazione implicita. Separare drift sotto carico da recupero dopo scarico e da incertezza della misura. Non inferire creep intrinseco del trasduttore senza isolare altri fattori.

## Software ora
Python: generare serie sintetiche con drift noto, variazioni reali di carico, temperatura, step, campioni mancanti e revisioni. Proporre 24 fixture con endpoint anticipati/tardivi, tara cambiata, riordino, duplicati e conflitto. Criteri: differenze uguali al calcolo di riferimento per endpoint validi; nessun riepilogo completo quando manca un endpoint; revisione idempotente; nessuna correzione fisica automatica. Confrontare byte dei riepiloghi e della serie includendo i metadati; risultati simulati separati da misure.

## Hardware e sicurezza
3–4 board, due celle/moduli di lettura, masse inerti note, supporto stabile, termometro e bilancia di riferimento adeguata; prove supervisionate con carichi modesti entro specifica, niente pesatura di persone, carichi sospesi, automazione di dosaggi o attestazioni commerciali. Ripetere carico costante e scarico a tempi prefissati, confrontare con riferimento e condizioni. Misurare ripetibilità, differenze, recupero, tempi e consegne; non presumere accuratezza o range radio. Pseudonimi per ruoli di banco, nessun inventario sensibile, autenticazione, accesso minimo, dati grezzi privati se necessario.

## Differenze e riferimenti
UC-031 tratta la provenienza di calibrazione; UC-362 il ritardo delle sonde, UC-380 l'autoriscaldamento, UC-386 l'impatto di una verifica fuori tolleranza, UC-413 l'accordo fra sensori. Qui la variabile specifica è la durata del carico invariato e lo zero dopo scarico. Fonte tecnica: https://www.interfaceforce.com/support/technical-library/ e https://www.laumas.com/it/blog/guide/come-scegliere-una-cella-di-carico-guida-alle-caratteristiche-tecniche/ . Non si propone una prova normativa né una certificazione. Nessuna implementazione o misura.
