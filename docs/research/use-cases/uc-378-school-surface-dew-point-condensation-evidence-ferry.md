# UC-378 — IoT: punto di rugiada, temperatura delle superfici e condensa verificabile

**Stato (7 dicembre 2026):** proposta documentale, non implementata/testata. Difficoltà media, medio-alta per metrologia e controlli. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema e scenario
Due aule/laboratori scolastici registrano la stessa temperatura dell'aria e umidità relativa, ma una superficie è più fredda dell'altra. L'umidità relativa da sola non permette di stabilire se si formerà condensa. Il punto di rugiada è la temperatura a cui l'aria, raffreddata a parità di contenuto di vapore e pressione, raggiunge la saturazione. Confrontarlo con la temperatura locale della superficie è utile per riconoscere condizioni compatibili con condensa, non per dimostrarne la presenza o diagnosticare danni.
Esempio **teorico**: aria a 20 °C e 70% RH -> punto di rugiada circa 14,4 °C (approssimazione). Superficie a 12 °C: margine negativo; a 17 °C: positivo. Non sono misure di edifici reali. Scenario: postazioni dimostrative autorizzate a Milazzo e Venetico/Rometta, con una piastrina inerte e sonde a bassissima tensione separate dall'acqua. Non monitorare abitazioni, occupanti, condizioni sanitarie o edifici non autorizzati.

## Attori e perché PollicinoNet
Docenti, studenti volontari come relay, logger a sito fisso, sensore temperatura/umidità dell'aria e sonda di superficie, collector e verificatore indipendente. I riepiloghi compatti di un esperimento possono raggiungere l'altro laboratorio in differita, mentre le serie complete e le evidenze seguono altri bearer. Ricevere correttamente un record non significa che l'osservazione fisica sia corretta.
- DISCOVERY: finestra di misure disponibile, richiesta di evidenza; EXACT: dati grezzi, metodo, versione, riferimenti, hash e qualità. SEMANTIC: descrizione non autoritativa.
- LoRa per riepiloghi e richieste supportate; BLE per logger locale; Wi-Fi/Internet/USB per serie e metodo; trasporto fisico dei log durante contatti autorizzati.

## Modello e qualità
`Observation={site_alias,session_id,surface_id,air_temperature_C,RH_pct,surface_temperature_C,time_window,clock_quality,sensor_ids,calibration_refs,uncertainties,formula_version,dew_point_interval,margin_interval,reference_evidence_hash,revision}`.
Margine M = T_superficie − T_rugiada. Usare misure co-localizzate e temporalmente compatibili, unità e intervallo di validità del metodo espliciti. Se gli intervalli sono [Smin,Smax] e [Dmin,Dmax], una stima conservativa del margine è [Smin-Dmax,Smax-Dmin]; assumere limiti validi e dichiararne il significato, non chiamarli automaticamente intervalli di confidenza. Se il limite superiore è sotto zero: CONDIZIONE_COMPATIBILE; se il limite inferiore è sopra zero: MARGINE_POSITIVO_NELLA_FINESTRA; altrimenti AMBIGUO. Dati assenti o disallineati: UNKNOWN. Presenza di gocce richiede osservazione indipendente della specifica superficie, non viene derivata dal margine. Nessuna diagnosi di muffa/corrosione o garanzia di sicurezza.

## Software subito
24 finestre sintetiche di misure con 3 postazioni, confronto punto di rugiada tramite approssimazione dichiarata (ad esempio da pressione di saturazione FAO, limitando dominio al caso didattico sopra 0 °C), temperatura superficie indipendente, incertezze e lacune. Fixture per margine negativo, positivo, intervallo che attraversa zero, RH invalida, superficie errata, record ritardato e revisione. Oracle indipendente su valori/intervalli noti; gate: nessuna classificazione fisica certa da sola RH, nessun margine da finestre incompatibili, nessuna osservazione di gocce inventata. Contabilizzare byte di controllo e richieste di serie, non simulare prestazioni radio come dati fisici.

## Hardware reale
3–4 schede, 2 PC, due sonde di temperatura, igrometro/termometro e riferimento per superficie, piastra inerte e osservazione visiva documentata. Raffreddare soltanto la piastra innocua in una prova supervisionata (ad esempio impacco fresco separato dalle elettroniche); nessun esperimento su PCB alimentati, batterie, rete elettrica o strutture. Controllare sincronizzazione e accuratezza di misura; osservare gocce se presenti e annotare assenze/ignoti. Prima banco; poi scambio di riepiloghi fra checkpoint scolastici autorizzati. Misurare i ritardi reali e la qualità delle misure, non presupporre copertura.

## Privacy e sicurezza
Alias di postazione, firme sui risultati e revisioni, limiti parser e conservazione, fotografie solo della piastra senza persone; evitare monitoraggio di presenza o abitazioni. I dati non costituiscono valutazione di abitabilità né allerta.

## Originalità e fonti
UC-214 riguarda umidità dentro enclosure e ispezioni, UC-309 gli effetti della RH sui sensori PM, UC-319 la manutenzione dei connettori costieri. UC-378 introduce la **differenza fra temperatura della superficie e punto di rugiada con intervallo di incertezza e verifica visiva distinta**, su campioni innocui. Può contribuire alla progettazione di futuri checkpoint protetti, senza dimostrare danni o guasti.
- [FAO, Meteorological data](https://www.fao.org/4/X0490e/x0490e07.htm): punto di rugiada, pressione di saturazione, cautela nella qualità dei dati.
- [ASHRAE, Measurement and Instruments, dew-point hygrometers](https://handbook.ashrae.org/handbooks/F25/IP/f25_ch38/F25_Ch38_ip.aspx): principio di condensazione su superficie e incertezza di misura.
