# UC-397 — Esercitazioni: coordinate di griglia e revisione della mappa cartacea

**Stato (14 dicembre 2026):** proposta documentale, non implementata né collaudata. Difficoltà media software, medio-alta organizzazione. PHY LoRa congelato, MAC, firmware e driver invariati. Solo esercitazioni in spazi autorizzati.

## Problema concreto
Una squadra comunica «materiale dimostrativo in B3» con una mappa cartacea del campus. Un altro gruppo ha una revisione con origine della griglia spostata di una colonna. B3 ora indica un'altra area. Non basta ricevere correttamente il messaggio: il riferimento deve essere interpretato nel sistema per cui è stato prodotto.
Esempio fittizio: mappa A, origine (0,0), celle da 10 m; mappa B, origine (10,0), stesso passo. Con indici colonna A=0, B=1 e riga 1=0, B3 identifica rispettivamente gli intervalli [10,20) e [20,30) sull'asse x, [20,30) sull'asse y. Nessuna coordinata reale. Una cella è un'area, non un punto GPS.

## Attori e scenario Messina
Docente/facilitatore, due gruppi scolastici, verificatore cartografico, cache in tre checkpoint autorizzati, 4–6 relay volontari degli studenti. Prima in aula a Milazzo con mappe fittizie, poi scambio fra Milazzo, Venetico e Rometta durante spostamenti normali. Store-and-forward significa conservare una capsula localmente e inoltrarla quando si incontra un nodo utile; non implica collegamento radio diretto tra comuni.

## Perché PollicinoNet e bearer
Una coordinata compatta, vincolata alla griglia esatta, può viaggiare molto prima della carta completa.
- DISCOVERY: riferimento breve a map pack o revisione da risolvere, non prova dell'identità.
- EXACT: record originale con scenario, map_id, revision_hash, grid_profile_hash, cell_id, unità, origine, orientamento, estensione, evento e scadenza; manifest della griglia separato se non entra nell'envelope esistente.
- SEMANTIC: visualizzazione esplicativa, mai sostituto della posizione esatta.
- LoRa: piccoli riferimenti/avvisi entro limiti dell'adapter; BLE: confronto locale delle revisioni; Wi-Fi/Internet: mappe e manifest completi; USB o stampa: consegna fisica delle mappe (verificare etichetta e revisione in mano).
Non modificare il PHY; se la capsula non entra si usa discovery e successivo bearer più capiente.

## Regola applicativa proposta
MATCHED solo se mappa/griglia, cella valida e scenario coincidono; MISSING_MAP se il manifest non è disponibile; INCOMPATIBLE_GRID in caso di differenza; EXPIRED per messaggio scaduto. Un'equivalenza fra revisioni richiede trasformazione esplicita, controllata e approvata; nessuna conversione automatica se una cella corrisponde a più celle o è fuori estensione. Preservare sempre il riferimento originale; un ACK tecnico non dimostra interpretazione corretta.

## Test software da eseguire
Python: tre cache virtuali, 12 messaggi sintetici e 4 mappe con origine, verso assi, scala o legenda diversi. Iniettare perdita, duplicati, revisioni tardive, profilo assente, cella invalida e messaggi scaduti. Oracle: geometrie artificiali note, controllo di ogni rettangolo atteso. PASS: zero associazioni errate approvate; zero riferimenti ignoti trasformati in punti; duplicati idempotenti; recupero successivo del manifest risolve solo i casi compatibili. Misurare byte di metadati e richieste di mappe, non stimare range.

## Prove fisiche da eseguire
4–6 schede già configurate, due PC, mappe stampate fittizie, gettoni, due gruppi supervisionati. Separare consegna radio, verifica della revisione e interpretazione umana; confronto con carta originale e registro indipendente. Misurare completamento e tempi solo dopo prova reale; nessun invio di avvisi pubblici, nessuna navigazione in emergenze.

## Privacy e sicurezza
Mappe artificiali prive di abitazioni, persone e percorsi privati; autorizzazioni e autenticazione applicativa da validare, separazione scenario/epoca, quote, scadenze, difesa da replay e manifest manipolati. Nessun tracciamento GPS; nessuna impersonificazione di autorità. Il digest verifica integrità, non autorità. Non è un sistema di soccorso.

## Distinzione e fonti
UC-017 trasporta mappe, UC-049 descrive transitabilità, UC-122 modifica feature, UC-132 aggiorna/cancella avvisi, UC-142 consegna a luoghi, UC-200 documenta decisioni in esercitazione, UC-318 verifica comprensione, UC-329 georeferenzia carte storiche e UC-360 corregge dispense stampate. Qui la novità è il binding fra coordinata di griglia locale e revisione fisica della mappa, con rifiuto esplicito di riferimenti ambigui.
Riferimento didattico: [Ordnance Survey, Grid References](https://www.ordnancesurvey.co.uk/mapzone/map-skills/grid-references) (principio delle celle; non adozione della griglia britannica). [PollicinoNet](../pollicinonet.md). Nessuna evidenza sperimentale prodotta.
