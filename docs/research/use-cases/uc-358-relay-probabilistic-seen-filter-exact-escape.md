# UC-358 — Relay: falsi positivi nella memoria dei messaggi già visti

**Stato:** proposta documentale del 1 dicembre 2026. Non implementata né collaudata. Difficoltà medio-alta. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema concreto
Una scheda con poca memoria può usare un filtro probabilistico (es. Bloom) per ricordare rapidamente gli identificativi già incontrati. Un nuovo messaggio X può ottenere la stessa risposta «forse presente» di uno già visto, benché non sia mai stato ricevuto. Se il relay lo elimina o il mittente smette di proporlo, X può rimanere escluso ad ogni incontro: ripetere la stessa interrogazione sullo stesso filtro non è una nuova possibilità indipendente.

## Attori e scenario messinese
Sorgente di capsule pubbliche sintetiche, due relay volontari, checkpoint/collector scolastico e docente osservatore. A Milazzo una sorgente crea X, un relay di prova lo porta verso un checkpoint a Venetico via contatti separati; un altro relay può portare una richiesta EXACT da Rometta. Prima si emula tutto in laboratorio con ruoli fittizi. Nessun collegamento radio fra comuni è presunto.

## Perché PollicinoNet e contratto
Store-carry-forward rende importante non scartare silenziosamente un messaggio mai consegnato a causa di un riassunto approssimato. DISCOVERY: hint probabilistico circoscritto alla campagna e al peer/epoca; EXACT: identità completa autenticata, stato durevole e ricevuta con significato esplicito; SEMANTIC: «possibile duplicato», non «consegnato».
Schema logico, non formato radio: SeenHint={scope,filter_epoch,profile,age,bitset}; Pending={event_id,content_hash,authorization_scope,expiry,attempt_budget,state}; ExactStatus={event_id,scope,epoch,status,evidence_ref,auth}. Separare SEEN (osservazione passata), HELD (copia ancora disponibile) e ACCEPTED (accettazione applicativa). Il filtro classico append-only non ha falsi negativi rispetto all'insieme inserito, ma un filtro vecchio non rappresenta necessariamente lo stato attuale del peer. Un positivo può solo ridurre la priorità temporaneamente. Consultare lo stato esatto locale se disponibile, altrimenti conservare la richiesta in attesa di una verifica autorizzata; dopo attese o contatti utili configurati, riservare una quota limitata a query esatte/ritentativi anche se il filtro continua a rispondere positivo. Mai confermare custodia o accettazione sulla sola base del filtro. Risposte sconosciute restano tali; scadenza/budget esaurito produce esito esplicito non consegnato/ignoto. Nessuna garanzia di consegna senza contatti e capacità utili.

## Bearer
LoRa: hint, query/stato compatti se compatibili con il bearer attuale; BLE: filtro o richieste esatte ravvicinate; Wi-Fi/Internet: ledger e oggetti autorizzati; USB/trasporto fisico: copia di laboratorio e log. Le identità esatte non devono essere accorciate senza risoluzione verificata.

## Software ora
5 nodi, 80 ID artificiali, filtro volutamente piccolo (es. 64 bit, 3 hash deterministici) per costruire falsi positivi riproducibili, 24 finestre di contatto, oracolo separato. Confrontare scarto sul positivo, ledger esatto, filtro con verifica/escape limitato. Iniettare X assente ma positivo ripetuto, evizione dopo SEEN, epoca vecchia, perdita di ACK, reboot, filtro alterato, scadenze e contatti senza capacità. Misurare falsi scarti, consegne distinte, byte applicativi, memoria, tentativi e tempi simulati, non airtime. PASS: zero accettazioni false; nessuna eliminazione silenziosa dovuta al solo filtro; nel caso controllato con contatto esatto e capacità sufficiente X torna eleggibile; tentativi sempre entro budget. Confrontare anche il costo aggiuntivo della verifica, senza presumere miglioramenti.

## Hardware
4–5 schede LoRa, due PC, checkpoint fissi, contatti A→B e B→C separati; popolare lo stesso filtro sintetico, registrare stato e ricevute su entrambi i lati. Prima test in ambiente autorizzato; misurare soltanto in seguito tempi effettivi, PDR con denominatore, airtime e consumo con strumenti appropriati. Nessun cambio PHY o traffico aggressivo.

## Privacy e sicurezza
ID casuali di campagna, nessun itinerario studente, filtri non pubblici per inventari sensibili (un filtro può rivelare membership), autenticazione e scope, quote di parsing e retry, no probe arbitrari su contenuti privati. Il filtro non è una prova né un controllo di accesso.

## Distinzione e riferimento
UC-152 studia la riconciliazione di inventari e falsi positivi; UC-240 limita loop ed eco; UC-274 risolve collisioni di hint; UC-346 distingue evento e contenuto; UC-352 circoscrive MISS locali. Qui il guasto è **la soppressione ripetuta di un evento nuovo a causa della memoria probabilistica dei visti**, con via di uscita esatta e budget anche in incontri disgiunti. Riferimento: [Bloom Filters, Adaptivity, and the Dictionary Problem](https://arxiv.org/abs/1711.01616), che distingue membership approssimata e falsi positivi ripetuti. Non è prova di prestazioni del progetto.
