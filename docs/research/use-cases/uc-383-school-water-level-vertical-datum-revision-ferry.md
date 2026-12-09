# UC-383 — Osservatorio idrico didattico: livelli riferiti a zeri differenti

**Stato:** proposta documentale, 9 dicembre 2026. Nessun test eseguito. Difficoltà media nel software, medio-alta nella verifica metrologica. PHY LoRa congelato, MAC, firmware e driver invariati. Nessun mareografo installato, nessuna allerta o previsione.

## Problema e scenario

Due sensori comunicano 18 cm e 28 cm di livello. Se gli zeri degli strumenti sono distanti 10 cm rispetto allo stesso riferimento, potrebbero descrivere esattamente lo stesso livello. Esempio: A ha zero a +10 cm, B a 0 cm, quindi A misura 18 cm + 10 cm = 28 cm e B misura 28 cm + 0 cm = 28 cm nel riferimento comune. Numeri fittizi. Se una staffa viene sostituita e il nuovo zero non viene registrato, una serie può presentare un salto apparente. Ricevere il record su LoRa non certifica la quota.

Il primo esperimento usa due righelli o sonde di livello su un recipiente da banco, riferimento fisso comune e marcatori misurati indipendentemente. In seguito scuole di Milazzo, Spadafora e Rometta possono ripetere lo stesso protocollo in vasche separate, scambiandosi le evidenze. Solo in un progetto separato con enti competenti si potrebbero integrare serie pubbliche di stazioni costiere e riferimenti verticali ufficiali; non attribuire un riferimento geodetico a un banco o prolungare un datum locale ad altre coste senza misure. Attori: logger, docente, operatore di calibrazione, collector, cache, 3–4 relay volontari degli studenti.

## Perché PollicinoNet e bearer

Le letture e i riferimenti di calibrazione possono viaggiare separatamente e ricongiungersi quando arriva il manifest corretto. LoRa: lettura minima, ID di epoca, richiesta del riferimento, stato di qualità se compatibili con l'adapter; BLE: log e diagnostica locale; Wi-Fi/LAN/Internet: serie complete e documenti di calibrazione; USB/trasporto fisico: prove, strumenti e supporti. DISCOVERY indica disponibilità dei record, EXACT lega misura grezza, datum e trasformazione, SEMANTIC descrive la tendenza senza sostituire i numeri.

## Schema e regola proposta

Record={station_id, observation_id, sequence, observed_window, clock_quality, sensor_id, mounting_epoch, raw_height, unit, reference_id, method_version, quality, evidence_hash}. ReferenceLink={station_id, mounting_epoch, local_reference_id, target_reference_id, signed_offset, units, valid_interval, independent_check_ref, uncertainty_bound, revision, signer}. Convenzione del primo banco: z_target = h_local + offset, assi e unità uguali. Conservare il grezzo; produrre valori derivati con la versione del riferimento e il metodo. Per incertezze date come limiti assoluti, sommare conservativamente i limiti della misura e dell'offset; non assumere indipendenza statistica. Riferimento mancante, revocato, ambiguo o fuori validità -> NON_COMPARABILE, non zero. Dopo manutenzione nuova epoca; ricalcolare una vecchia serie solo con mapping autorizzato valido per quell'epoca; non sostituire i dati grezzi. Stati RAW, REFERENCE_PENDING, ALIGNED_FOR_PROFILE, NON_COMPARABLE, SUSPECT, MISSING. Anche con riferimento comune, fenomeni in luoghi/tempi diversi non sono automaticamente la stessa osservazione.

NOAA spiega che i datums sono riferimenti di quota e quelli di marea sono locali, recuperabili tramite capisaldi: [Tidal Datums](https://tidesandcurrents.noaa.gov/datum_options.html). È una fonte concettuale, non un datum applicabile a Messina.

## Software subito (piano)

24 coppie di osservazioni sintetiche su 2 logger virtuali, offsets di segno opposto, tre epoche di montaggio, unità diverse, mapping mancante, correzione tardiva, duplicati, disallineamento temporale e riferimento incompatibile. Simulare lo store-and-forward su contatti disgiunti. Confrontare il grafico ingenuo delle letture ricevute con trasformazione versionata e oracolo di livello comune. PASS: zero confronti certi senza riferimento compatibile/valido, zero modifiche al dato grezzo, nessun doppio conteggio, risultato allineato entro la tolleranza predefinita per casi validi; valori ambigui e ritardi espliciti. Misurare byte di controllo e completamento dei record in simulazione, non accuratezza strumentale reale.

## Hardware e limiti

3–4 schede, 2 PC, recipiente stabile, due righelli o sonde idonee a bassissima tensione, riferimento indipendente a secco per i marcatori, elettronica protetta da acqua. Ripetere misure di banco con livello fisso e cambio di zero, controllare che il collettore recuperi il mapping dopo la lettura. Misurare errore di allineamento e incertezza della prova specifica, consegna applicativa, ritardi. Nessuna installazione costiera, accesso a moli o corsi d'acqua nella prima fase. In campo soltanto con autorizzazione, supervisione adulta e protocollo separato. Nessuna conclusione su alluvioni, maree locali, navigazione o disponibilità idrica operativa.

## Privacy e sicurezza

ID di stazioni fisse autorizzate, nessuna geolocalizzazione di studenti, coordinate pubbliche solo se necessarie. Manifest e correzioni autenticati, controllo unità, range e limiti di parsing; il relay non può riscrivere misure o riferimenti. Nessun accesso a dati sensibili o a reti operative.

## Distinzione

[UC-323](uc-323-school-tank-ultrasonic-level-echo-quality-ferry.md) distingue eco valido e geometria del recipiente; [UC-331](uc-331-school-barometric-pressure-altitude-context-ferry.md) distingue pressione di stazione e derivata; [UC-356](uc-356-school-sensor-redeployment-channel-binding-evidence.md) gestisce associazione fisica sensore-canale. UC-383 isola la trasformazione fra zeri verticali espliciti, la sua validità nel tempo e l'impossibilità di confrontare direttamente livelli non omogenei.
