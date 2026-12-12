# UC-393 — IoT: umidità del suolo per massa o per volume, con riferimento esplicito

**Stato (12 dicembre 2026):** proposta documentale non implementata/testata. Difficoltà media software, medio-alta per misure fisiche comparabili. Nessuna misura di campo, nessun consiglio irriguo. PHY LoRa congelato invariato.

## Problema concreto
Due scuole riportano entrambe il 20% di umidità del terreno. La prima usa massa d'acqua rispetto alla massa secca del terreno, la seconda volume d'acqua rispetto al volume totale del campione. Questi numeri non descrivono necessariamente lo stesso stato. Anche un sensore capacitivo può restituire un indice grezzo, non una percentuale verificata.

Esempio artificiale: massa secca 100 g, massa umida 120 g, volume originale 80 cm³. Massa d'acqua 20 g, contenuto gravimetrico 0,20 g/g; assumendo densità acqua 1 g/cm³, contenuto volumetrico 20/80 = 0,25 cm³/cm³. In generale theta_v = theta_g * rho_bulk / rho_water, con densità apparente riferita allo stesso campione o campione rappresentativo qualificato. Il 20% e il 25% sono entrambi compatibili con l'esempio, non dati sperimentali.

## Attori e scenario provinciale
Docenti di informatica e scienze, orti scolastici autorizzati, logger/sensori, bilancia e campioni didattici, collector, 3–4 schede LoRa. Milazzo e Venetico come ipotetici laboratori, Rometta come replica; studenti volontari portano riepiloghi e riferimenti ai dati, non campioni da siti pericolosi. Nessun collegamento diretto tra comuni presunto.

## Perché PollicinoNet e bearer
Misure, versioni di calibrazione e dati di densità possono arrivare in tempi differenti. Lo store-and-forward mantiene il legame con la stessa osservazione, permette di richiedere solo il dato di riferimento mancante e impedisce aggregazioni premature.
- LoRa: ID osservazione, tipo di misura, valore e qualità o riferimento compatto nei limiti esistenti.
- BLE: lettura locale del logger; Wi-Fi/Internet: serie complete, protocolli e tabelle; USB/SD o trasporto fisico autorizzato: evidenze più grandi.
- EXACT per misure/manifest; DISCOVERY per localizzarli, SEMANTIC solo per spiegazioni non autorevoli.

## Record e interpretazione proposta
sample_id, method_id, sample_volume, wet_mass, dry_mass, bulk_density, water_density_assumption, raw_sensor_value, calibration_revision, quantity_kind (MASS_RATIO/VOLUME_RATIO/RAW_INDEX), unit, time_window, quality, uncertainty, source_hash. Mantenere dati originali e derivati distinti. Validare masse, volume positivo, unità e metodo, identità e rappresentatività del riferimento, range fisico con incertezza; non troncare silenziosamente valori impossibili. Conversione ammessa solo con densità valida e unità coerenti; altrimenti NON_COMPARABLE. Mai usare la densità di un altro terreno soltanto perché è disponibile nella cache. Il 20% gravimetrico non è necessariamente un 20% volumetrico. Nessuna inferenza sul fabbisogno delle colture.

## Software proposto (non eseguito)
24 campioni sintetici distribuiti fra tre cache: basi diverse, densità mancanti, incertezze, unità miste, sensore grezzo, manifest tardivi, campioni scambiati e duplicati. Confrontare aggregazione ingenua di percentuali e conversione qualificata con oracle dimensionale. PASS: zero conversioni non supportate, zero valori grezzi etichettati come umidità fisica, risultati nominali ammessi coerenti con l'oracle entro tolleranza numerica dichiarata prima del test. Rendere esplicita l'incertezza e non certificare soglie se l'intervallo le attraversa. Misurare numero di campioni confrontabili, byte di evidenza richiesti e stato prima/dopo riconciliazione.

## Hardware necessario
3–4 schede, 2 PC, due sonde idonee, bilancia, contenitori di volume noto e campioni innocui. Prima esercizio con masse simulate e acqua dosata su materiale didattico già asciutto e qualificato; poi solo con laboratorio idoneo e supervisione docente, protocollo di essiccazione e riferimento indipendente approvati. Nessuna essiccazione improvvisata in forno domestico, niente elettronica vicino a liquidi o campioni contaminati. Misurare incertezza di bilancia/volume, risposta del sensore e completezza trasporto; non confondere accuratezza fisica con consegna esatta.

## Privacy e sicurezza
Solo campioni scolastici non personali; posizione al livello del checkpoint autorizzato, niente coordinate private o traiettorie. Manifest autenticati, controllo unità, limiti su numeri e dimensioni, conservazione circoscritta; nessun comando automatico a pompe/valvole.

## Novità rispetto al catalogo
[UC-031](uc-031-sensor-calibration-provenance-ferry.md) e [UC-166](uc-166-opportunistic-colocation-sensor-cross-calibration-courier.md) affrontano calibrazione generale; [UC-146](uc-146-rural-irrigation-need-water-budget-courier.md) fabbisogno e budget; [UC-269](uc-269-coastal-school-soil-conductivity-context-evidence-ferry.md) conducibilità contestualizzata; [UC-335](uc-335-school-soil-infiltration-method-provenance-courier.md) infiltrazione; [UC-317](uc-317-peloritani-dead-litter-moisture-sample-quality-ferry.md) lettiera vegetale. Qui l'incertezza specifica è la base della quantità e la densità apparente necessaria per convertire campioni di suolo. Riferimento: [NC State Extension, Calibrating Soil-Water Measuring Devices](https://content.ces.ncsu.edu/calibrating-soil-water-measuring-devices), non validazione del nostro hardware.

Torna al [catalogo](CATALOG.md) e all'[indice giornaliero](INDEX-2026-12-12.md).
