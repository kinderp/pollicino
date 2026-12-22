# UC-421 — Trasporti offline: fermate ripetute, direzione e posizione nella corsa

**Stato (22 dicembre 2026):** proposta documentale, non implementata né collaudata. Difficoltà media software, medio-alta per dati operatore reali. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema concreto
Una linea circolare dimostrativa tocca A alle 13:00, B alle 13:10, C alle 13:20 e nuovamente A alle 13:30. Un aggiornamento riferito solo alla fermata A potrebbe essere applicato al passaggio sbagliato. Inoltre la presenza di una fermata nella sequenza non implica che si possa salire o scendere. Una cache deve rispondere a una richiesta di percorso programmato distinguendo occorrenze, ordine e vincoli, non soltanto trovare due nomi nello stesso elenco.

## Attori e scenario Messina
Docente curatore di un mini-feed sintetico, app offline, cache a Milazzo, Spadafora, Rometta e Venetico, 4–6 relay degli studenti e revisore. Le schede portano aggiornamenti in contatti disgiunti durante normali spostamenti, senza registrare i tragitti. Nessuna linea, fermata, corsa o orario reale viene qui proposto; nessuna copertura RF intercomunale presunta. Non installare dispositivi sui mezzi pubblici senza autorizzazione.

## Perché PollicinoNet e bearer
LoRa può annunciare la revisione del feed e piccoli aggiornamenti di singole occorrenze, se compatibili con l'adapter e il budget correnti. BLE per scambio locale di manifest; Wi-Fi/LAN, Internet opzionale o USB/trasporto fisico per snapshot e tabelle. DISCOVERY individua versione e oggetto; EXACT verifica la revisione e le tabelle complete, SEMANTIC può spiegare un itinerario ma non sostituire i record autorevoli. Il relay non necessita di un collegamento end-to-end mentre si sposta.

## Contratto candidato, non approvato
Chiave: feed/autorità, revisione, giorno di servizio, trip_id e, se necessario, identificatore dell'istanza della corsa, stop_sequence. stop_id identifica il luogo, non il suo passaggio. Per una corsa ordinaria, salita e discesa devono appartenere alla stessa istanza coerente e la sequenza di discesa deve essere successiva a quella di salita. Verificare regole pickup/drop-off e stato del calendario (UC-376). Nel prototipo supportare solo corse programmate con salita/discesa ordinaria o vietata; casi a prenotazione, frequenza, finestre flessibili o dati incompleti: UNSUPPORTED/UNKNOWN, non promettere fattibilità. Le revisioni sono atomiche rispetto allo snapshot: aggiornamento ambiguo, estraneo o non autorizzato messo in quarantena; duplicati idempotenti. Non inferire puntualità, disponibilità di posti, arrivo reale o sicurezza del viaggio.

| Sequenza | Fermata fittizia | Ora | Salita |
|---|---|---|---|
| 10 | A | 13:00 | sì |
| 20 | B | 13:10 | sì |
| 30 | C | 13:20 | sì |
| 40 | A | 13:30 | no |

Un aggiornamento di A con sequence=40 riguarda soltanto l'ultimo passaggio; senza sequence non applicarlo automaticamente. Da C a B la corsa mostrata non offre un segmento successivo, anche se entrambi i nomi compaiono.

## Software immediato
Python/SQLite, tre cache virtuali, 24 fixture di corse fittizie (loop, sequenze non consecutive, fermata ripetuta, salita vietata, discesa vietata, cambio revisione, duplicati, corse dopo mezzanotte, aggiornamenti senza occurrence, partizioni). Oracolo centralizzato su snapshot coerente. Accettazione: nessun percorso falso per ordine/permessi, nessuna modifica al passaggio sbagliato; esito UNKNOWN se il dato è insufficiente. Misurare byte serializzati di snapshot e aggiornamenti, tempi virtuali e completezza; non risultati radio.

## Prova reale necessaria
4–6 schede, due PC o smartphone e cache offline in due checkpoint scolastici; consegnare revisioni sintetiche, verificare ricezione, byte, ritardi e identità dell'aggiornamento. Confrontare con BLE/Wi-Fi-only, senza cambiare PHY. Nessun uso per organizzare viaggi effettivi prima di verifica e autorizzazione operatore.

## Privacy e sicurezza
Feed pubblici autorizzati o sintetici, nessuna richiesta di viaggio personale nei log, nessuna localizzazione studenti. Manifest autenticati come requisito da validare, limiti parser, protezione replay/revisioni, display visibile di validità e fonte; nessuna fiducia implicita nell'hint. Non acquisire dati da dispositivi o servizi non autorizzati.

## Anti-duplicati e fonti
UC-055 riguarda aggiornamenti di servizio e arrivi, UC-376 calendari/eccezioni, UC-049 passabilità, UC-208 accessibilità dei sentieri. UC-421 isola identità di un passaggio ripetuto e ordinamento/policy di salita-discesa nella stessa corsa. GTFS Schedule (stop_times: chiave trip_id, stop_sequence) e GTFS Realtime (stop_sequence per stop_id ripetuti): https://gtfs.org/documentation/schedule/reference/ e https://gtfs.org/documentation/realtime/reference/ . Consultati il 22 dicembre 2026. Non si presume implementazione GTFS nel core PollicinoNet.
