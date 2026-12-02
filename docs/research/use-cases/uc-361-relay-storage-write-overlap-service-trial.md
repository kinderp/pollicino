# UC-361 — Relay LoRa: disponibilità del servizio durante scritture persistenti

**Stato:** proposta documentale, 2 dicembre 2026. Nessun test eseguito. Difficoltà medio-alta. PHY LoRa congelato, MAC, driver e firmware invariati.

## Problema, attori e scenario Messina
Il relay di uno studente sta salvando messaggi in memoria quando incontra un checkpoint. Anche se il segnale radio è buono, una scrittura persistente potrebbe ritardare il servizio locale. Non sappiamo se ciò accada sulle schede in uso. Docente, mittente di prova, relay candidato, ricevitore indipendente, PC collector. Primo banco a Milazzo, poi checkpoint autorizzati a Venetico e Rometta con studenti volontari store-and-forward; nessuna copertura fra comuni presunta.

## Perché PollicinoNet e bearer
La custodia richiede persistenza (UC-253) ma i contatti sono brevi. Separare costo del salvataggio, ricezione e accettazione applicativa permette di valutare il compromesso senza rinunciare alla durabilità. LoRa: capsule e ricevute compatte nell'adapter esistente; BLE: diagnostica se esposta; Wi-Fi/Internet: log e report; USB/trasporto fisico: recupero log. DISCOVERY indica disponibilità di servizio, EXACT lega capsule e ricevute, SEMANTIC descrive la condizione sperimentale, non la tecnologia.

## Contratto e disegno appaiato
Confrontare A: carico locale ordinario con B: scritture applicative ordinarie aggiuntive, limitate e su storage di prova, alternate ABBA o ordine randomizzato con seed. Stessa board/revisione, firmware, posizione, alimentazione, antenna, payload, ritmo TX e impostazioni radio. Non disabilitare la persistenza obbligatoria in A; non scrivere in partizioni firmware e non forzare usura o condizioni fuori specifica. Se lo storage non è sullo stesso dispositivo, etichettare separatamente il test host; se le scritture non sono attivabili con le interfacce già disponibili, segnalare NOT_TESTABLE. Nessuna modifica firmware per aggiungere contatori.
Audit={campaign,block,board_rev,software_hash,storage_kind,load_condition,write_begin/end_if_observed,seq,tx_confirmed_if_exposed,rx_reference_if_observed,host_ingest,app_accept,queue_depth_if_exposed,clock_uncertainty,missing_reason}. Non scambiare TX richiesta per TX avvenuta; RX di riferimento non prova RX del candidato. Registrare separatamente richieste, TX osservate, esiti applicativi e non osservabili. Non inferire causalità o perdite RF da una semplice coincidenza.

## Software immediato (proposto)
4 nodi virtuali, 12 coppie di finestre e 96 capsule nominali; inserire ritardi sintetici del servizio storage, overflow, crash, ricevute tardive e log assenti. Confrontare FIFO e drain limitato senza ACK anticipato. PASS: nessuna custodia dichiarata prima del commit, nessuna perdita silenziosa e nessuna attribuzione RF inventata. Misurare in simulazione latenze, queue occupancy e deadline mancate; non equipararle a misure fisiche.

## Hardware necessario
4 schede, 2 PC, storage di prova sacrificabile; eventuale logger indipendente. Misurare tempi di scrittura osservabili, code e accettazioni per blocco, ripetizioni e incertezza; contabilizzare il budget radio esistente. Interrompere se reset, surriscaldamento o limiti storage. Eventuali modifiche applicative future richiedono review separata. Il test non dimostra durata della flash.

## Privacy e sicurezza
Capsule sintetiche, pseudonimi per campagna, nessuna posizione individuale, log a accesso ristretto e retention breve; quote di scrittura e validazione degli input.

## Distinzione e riferimento
UC-253 tutela durabilità dopo power cut; UC-277 localizza genericamente le perdite; UC-313 confronta attività Wi-Fi/BLE; UC-334 condizioni termiche. Qui si isola il carico di persistenza concorrente come variabile controllata. Espressif documenta vincoli di concorrenza della flash SPI0/1 su alcune configurazioni ESP32: https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/spi_flash/spi_flash_concurrency.html ; verificare SoC e versione effettivi, non trasferire automaticamente tali effetti alla board PollicinoNet.
