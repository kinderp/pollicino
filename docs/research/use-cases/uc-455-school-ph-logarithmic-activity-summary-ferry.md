# UC-455 — IoT/Raiatea: aggregazione del pH su scala logaritmica

**Stato (2 gennaio 2027):** proposta documentale, non implementata né misurata. Difficoltà media software, medio-alta metrologia. PHY LoRa congelato, MAC, firmware e driver invariati. [Indice](INDEX-2027-01-02.md) · [Catalogo](CATALOG.md).

## Problema, attori e scenario Messina
Il pH è logaritmico: pH = -log10(a_H), con attività relativa dello ione idrogeno. Per due osservazioni con pH 6 e 8, media aritmetica dei pH = 7; attività media = (10^-6 + 10^-8)/2 = 5,05e-7; il suo negativo logaritmo è circa 6,297. Le statistiche rispondono a domande diverse; nessuna delle due determina il pH di una miscela fisica, che dipende fra l'altro dagli equilibri chimici e dalla capacità tampone. Esempio matematico, nessuna misura.
Docenti di Scienze/Informatica, logger, revisore, laboratori di Milazzo e Venetico, collector a Rometta; relay volontari a checkpoint autorizzati di Spadafora. Iniziare con dati inventati, poi soluzioni tampone didattiche idonee in laboratorio, senza campionamento per potabilità.

## Perché PollicinoNet e bearer
Riepiloghi compatti per blocchi disgiunti permettono al collector di ricomporre statistiche di osservazioni, senza portare ogni lettura. DISCOVERY per profilo/manifest, EXACT per conteggi e ancoraggi, SEMANTIC per spiegare le differenze senza alterare dati. LoRa per conteggi piccoli e stato se entro budget; BLE per riepiloghi e diagnostica; Wi-Fi/Internet/SD/USB e trasporto fisico per dati originali, registri di calibrazione e documenti Raiatea.

## Contratto candidato
Fissare popolazione osservata e ponderazione (inizialmente una osservazione valida = un peso), griglia pH a centesimi, arrotondamento, temperatura e metodo comparabili, calibrazione, finestra e shard disgiunti. Per ogni shard trasmettere n_expected, n_valid, n_invalid, n_unknown, somma degli interi pH*100 e somma delle attività derivate dalla griglia. Per quest'ultima usare una tabella decimale versionata e quantizzata con errore noto; sommare in interi a precisione e limiti dichiarati, evitare overflow e dichiarare errore di quantizzazione propagato al log. Riferimento indipendente con Decimal ad alta precisione. Riepiloghi sovrapposti o profili diversi non sono sommabili; revisione sostituisce lo shard, non aggiunge una nuova misura. Con n_valid=0 nessuna media; con lacune indicare statistiche del sottoinsieme e copertura, non la popolazione completa. Nessun pH inventato per dato mancante, nessuna conversione di attività a concentrazione senza informazioni chimiche. Distinguere precisione numerica da incertezza della sonda.
Record: experiment, site_role, method_hash, calibration, grid_hash, expected_shards, shard_id, revision, valid_n, missing_n, sums, quality, source_hash. Conservare valori originali per revisione autorizzata.

## Software subito (proposta)
24 fixture candidate: valori uguali, differenza di due unità, peso per campione, blocchi sbilanciati, zero validi, sovrapposizioni, duplicati, revisioni, overflow, profili incompatibili, lacune. Accettazione: media aritmetica e trasformazione dell'attività media uguali al riferimento entro bound numerico dichiarato; aggregazione indipendente dall'ordine; nessun dato incompleto promosso a completo; nessuna previsione di miscela. Misurare costo dei riepiloghi rispetto ai raw incluso manifest. Non eseguito.

## Hardware e sicurezza
3–5 board, PC/Pi, due pH-metri didattici, tamponi commerciali idonei, termometro e strumenti di riferimento, procedure supervisionate e registri della calibrazione. Verificare ripetibilità, temperatura, incertezza e scambio effettivo delle capsule; non mescolare campioni per inferire il risultato. Nessuna attestazione di potabilità, salute ambientale, irrigazione o allerta, nessun dato personale; usare solo siti pubblici autorizzati e dati aggregati.
## Distinzione
UC-171 tratta cross-validazione della qualità dell'acqua (anche pH); UC-359 controlli e trascinamento; UC-407 istogrammi e quantili; UC-453 conversioni affini. Qui l'operatore non lineare e la scelta della statistica sono centrali. Definizione IUPAC Gold Book, v5.0.0: https://goldbook.iupac.org/terms/view/P04524 .
