# UC-405 — Edge AI/Romeo: verificare i tensori di ingresso prima dell'inferenza

**Stato (16 dicembre 2026):** proposta documentale, non implementata o collaudata. Difficoltà media software, medio-alta integrazione. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema e scenario Messina
Tre laboratori ricevono lo stesso modello AI per classificare componenti. Uno legge le immagini in RGB, un altro in BGR. Un pixel rosso (255,0,0) in RGB è rappresentato (0,0,255) in BGR; se si consegna BGR come se fosse RGB il modello riceve blu. Anche ordine delle dimensioni (HWC/CHW), tipo numerico, divisione per 255 e normalizzazione possono alterare l'ingresso. Un tensore è una struttura numerica multidimensionale; hash del file e del modello uguali non garantiscono valori d'ingresso uguali.
Attori: docente curatore a Milazzo, worker PC e Raspberry Pi/Romeo su banco, laboratori a Venetico e Rometta, cache Raiatea, revisore e 4–5 relay volontari.

## Perché PollicinoNet e bearer
Invece di inviare ogni immagine o tensore via LoRa, distribuire piccoli ID di profilo, risultato delle sonde, richiesta di artefatto e stato del gate. BLE piccoli pacchetti; Wi-Fi/Internet/USB/SSD/trasporto fisico per sonde, tensori, modelli e log autorizzati. DISCOVERY è un indizio; EXACT verifica bytes di ciascun artefatto canonico; SEMANTIC non è prova di conformità. Gli studenti possono portare aggiornamenti fra checkpoint senza connessione continua.

## Gate applicativo proposto
Sonda golden = input sintetico congelato più tensore di riferimento calcolato indipendentemente dal worker, con hash e specifica. Manifest firmato: model_id, input profile hash, fixture hash, decoder/versione, ordine canali, layout, dtype/endianness, scaling/mean/std, politica di arrotondamento, shape, serializzazione canonica, tolleranza predefinita e revisione. Partire da PPM o PNG sintetici RGB senza alpha/orientamento speciale, niente resize per isolare il colore; includere casi non simmetrici per svelare scambio di canali, layout e normalizzazione doppia. Profilo uint8: confronto esatto con bytes canonici e shape/dtype; profilo float: confronto numerico con tolleranza preregistrata, rifiuto NaN/Inf, non chiamarlo EXACT se i byte differiscono. Hash non ricostruisce il tensore.
Il worker esegue le sonde prima della valutazione, lega ricevuta a profilo, versione del software e fixture; cambi di configurazione invalidano l'ammissione precedente. Stati MISSING_PROBE, PROFILE_MISMATCH, PROBE_PASS_EXACT, PROBE_PASS_TOLERANCE, PROBE_FAIL. Una sonda superata prova solo i casi testati; un risultato autocertificato non dimostra esecuzione onesta e non misura accuratezza del modello. Verifica indipendente in laboratorio prima di promuovere risultati comparativi; nessun comando motori da risultati remoti.
Fonte: OpenCV, https://opencv.org/read-display-and-write-an-image-using-opencv/ (ordine BGR nel caricamento a colori predefinito).

## Software subito (proposto)
24 fixture sintetiche con pixel/forme asimmetrici, 3 worker virtuali e riferimento implementato separatamente con aritmetica esplicita. Iniettare RGB/BGR, HWC/CHW, /255 assente o doppia, dtype errato, profilo scaduto, hash mismatch, duplicati e sonde mancanti; includere controlli positivi e negativi. PASS: ogni pipeline valida prevista coincide con oracle nel regime scelto; ogni errore iniettato rilevabile dalle sonde viene respinto e nessun worker senza evidenza viene ammesso. Misurare false ammissioni, falsi blocchi, byte, tempo e costo di calcolo. Separare conformità ingresso, comportamento runtime e accuratezza semantica.

## Hardware, privacy, sicurezza
4–5 schede, 2–3 PC/Raspberry Pi, eventuale camera fissa per fase successiva con cartoncini colorati e oggetti inerti; la fase digitale non necessita di camera. Ripetere fixture congelate su software e hardware reali; misurare differenze di tensore, ricevute, ritardo e byte. La camera richiede prove indipendenti di illuminazione e colore, non assumere corrispondenza fisica dai soli pixel sintetici. Nessuna ripresa di persone, credenziali, percorsi o dati scolastici riservati; artefatti autorizzati, autenticazione, parsing bounded e nessuna esecuzione di codice proveniente da relay. Verificare limiti radio prima delle prove. Nessuna misura fisica o benchmark AI dichiarato.

## Distinzione
UC-127 documenta la provenienza e il replay di un'inferenza, UC-085 negozia varianti compatibili, UC-282 confronta epoche del modello, UC-387 trasforma coordinate dei box, UC-402 riconcilia tile. Qui si isola il gate pre-inferenza con sonde numeriche di ingresso e ricevuta riusabile solo per profilo verificato. È una specializzazione concreta di UC-127, non una nuova modalità PollicinoNet.
