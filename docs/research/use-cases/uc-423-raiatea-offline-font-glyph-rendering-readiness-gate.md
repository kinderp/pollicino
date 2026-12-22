# UC-423 — Raiatea: caratteri, font e leggibilità delle lezioni HTML offline

**Stato (22 dicembre 2026):** proposta documentale, non implementata né testata. Difficoltà media–medio-alta. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema concreto
Un laboratorio riceve una lezione HTML integra su elettronica e matematica, ma il browser cerca un font sul web. Offline il font manca; alcuni caratteri vengono visualizzati come quadratini o con un font sostitutivo. Il testo memorizzato è ancora corretto, ma la lezione potrebbe non essere utilizzabile. Un caso più sottile riguarda lettere combinate con accenti e scritture che richiedono shaping, cioè una corretta composizione delle forme grafiche. La sola presenza del codice Unicode nella mappa del font non è sufficiente.

## Attori e scenario Messina
Docenti autori di HTML/CSS e materiali STEM, Raiatea, cache, revisore, due ambienti browser isolati e 4–5 relay volontari a Milazzo, Venetico e Rometta. Un laboratorio prepara un pacchetto pubblico dimostrativo; gli altri segnalano font o profili mancanti e ricevono solo le dipendenze autorizzate. Nessuna traiettoria studente e nessuna copertura intercomunale presunta.

## Perché PollicinoNet e bearer
Il problema è spesso una dipendenza riutilizzabile già presente in una cache. LoRa trasporta il riferimento alla release, il ticket di dipendenza e l'esito di test compatibile con adapter/budget; BLE per manifest; Wi-Fi/LAN, Internet opzionale o USB/SSD/trasporto fisico per font e lezioni, mai file di font su LoRa per default. DISCOVERY individua la risorsa, EXACT verifica bytes e versione; SEMANTIC può spiegare un errore, non certificare la leggibilità.

## Gate candidato
Manifest con hash sorgente HTML/CSS, profilo browser/versione, font autorizzati (hash, licenza e ambito di redistribuzione), stringhe campione con caratteri di interesse, profilo di rendering, esito di review. Verificare in browser con rete esterna disabilitata e profilo pulito (no cache implicite), distinguendo:
- EXACT_OK: bytes verificati, non implica rendering.
- MISSING_DEPENDENCY: font richiesto assente.
- RENDER_UNCERTAIN: sostituzione non verificata, glifo mancante, shaping ignoto o differenza che può alterare la lettura.
- REVIEWED_READY: test offline e revisione del campione nel preciso ambiente dichiarato, con eventuale fallback esplicitamente ammesso.
- UNSUPPORTED: profilo o licenza non ammessi.
Esempi test: simboli Ω, µ, −, lettere con accenti, sequenze combinanti, un campione di scrittura complessa preparato da revisore competente; verificare anche selezione/copia del testo, reflow e leggibilità. Non imporre uguaglianza pixel fra browser: il criterio è il profilo e la review del significato/leggibilità, non la sola estetica. Non sostituire con immagini del testo come soluzione automatica.

## Software immediato
12 pacchetti HTML sintetici e almeno due profili browser virtuali: font locale presente/assente, CDN irraggiungibile, fallback ammesso/non ammesso, copertura incompleta, combinanti, versioni diverse, licenza sconosciuta, cache calda che maschera un errore, script o risorsa esterna non autorizzata. Isolare i browser e usare soltanto font redistribuibili approvati o fixture simulate; controllare richieste di rete, report di shaping ove disponibile, screenshot campione e review umana. Criterio: nessun READY se dipendenza necessaria, licenza o review mancante; non basta document.fonts.ready. Misurare byte delle dipendenze effettivamente richieste.

## Prova reale
4–5 board e due PC o Raspberry Pi con browser differenti, due checkpoint senza Internet: uno riceve la richiesta via relay e recupera il pacchetto via Wi-Fi locale o USB. Verificare hash, reale apertura offline, leggibilità su schermo e tempi/byte di consegna; non dichiarare conformità universale o accessibilità certificata.

## Privacy e sicurezza
Materiali pubblici/sintetici, nessun dato valutativo o font inventory personale completo. Verificare diritto di redistribuzione e uso dei font; sandbox, parsing limitato, script e richieste esterne disabilitati salvo profilo approvato. Manifest autenticati come requisito da validare. Non installare font di provenienza ignota nel sistema host.

## Anti-duplicati e riferimenti
UC-192 adattamento accessibile, UC-288 fedeltà della traduzione, UC-342 significato delle formule vocali, UC-229 dipendenze della lezione, UC-372 riproducibilità notebook e UC-414 fascicoli fisici. UC-423 isola rendering dei caratteri offline e validazione locale con font/fallback autorizzati, non il significato della traduzione. CSS Fonts Module Level 3 (W3C Recommendation, font matching e fallback): https://www.w3.org/TR/2018/REC-css-fonts-3-20180920/ ; CSS Fonts Level 4 (working draft consultato 22 dicembre 2026, non standard definitivo): https://www.w3.org/TR/css-fonts-4/ .
