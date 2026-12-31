# UC-449 — IoT: evaporazione da vaschetta con bilancio e lacune

**Stato (31 dicembre 2026):** proposta documentale, non implementata né collaudata. Difficoltà: media software, medio-alta per metrologia. PHY LoRa congelato, MAC, firmware e driver invariati. [Indice](INDEX-2026-12-31.md) · [Catalogo](CATALOG.md).

## Problema concreto
Un recipiente didattico ha livello iniziale 50 mm e finale 47 mm. Se nel frattempo piove per 5 mm e non ci sono altre entrate/uscite, nel modello a sezione costante l'evaporazione è 8 mm, non 3. Se c'è stata anche una perdita non misurata, non possiamo attribuire tutto all'evaporazione. Non scambiare acqua mancante con stima di fabbisogno irriguo. Riferimento: FAO, pan evaporation (https://www.fao.org/4/S2022E/s2022e07.htm); una vaschetta scolastica non è una stazione meteorologica calibrata.

## Attori e scenario Messina
Docenti di informatica/scienze, studenti osservatori e relay volontari, logger, collector, revisore, due o tre vaschette identiche su siti scolastici autorizzati (Milazzo, Venetico, Rometta, eventuale sito collinare nei Peloritani). Confrontare esposizione dichiarata e intervalli comuni, non presumere un risultato climatico. Iniziare al banco, con acqua contenuta e supervisionata.

## Perché PollicinoNet e bearer
Pioggia, misure dei livelli e registro di interventi possono giungere a orari diversi. Una capsula di riepilogo è sufficiente per ricomporre il bilancio se tutte le componenti sono disponibili; raw log disponibili per audit. LoRa: piccoli ID, livelli e qualità se ammessi dal profilo; BLE: acquisizione ravvicinata; Wi-Fi/LAN/Internet: raw, foto della vaschetta senza persone, manifest e confronti; SD/USB o trasporto fisico per log. DISCOVERY segnala intervalli mancanti; EXACT lega dati, metodo e revisione; SEMANTIC segnala il bilancio non operativo.

## Modello candidato
Su recipiente rigido a sezione costante, per intervallo chiuso [t0,t1], in mm equivalenti: E = h0 - h1 + P + A - R, dove P è pioggia entrata, A rabbocchi, R rimozioni misurate. Richiede assenza di perdite/spruzzi/trabocco/condensa non contabilizzati oppure limiti espliciti. Se ci sono ulteriori flussi sconosciuti, E non è identificabile; non clampare risultati negativi a zero. Se sono noti soltanto limiti sulle componenti, propagare intervalli e dichiarare assunzioni e incertezza. Non convertire a ETo o irrigazione senza metodo e calibrazione appropriati. Unità, area, esposizione, manutenzione, sincronizzazione e qualità fissate prima del confronto.
Record: pan_id, site_code, interval_id, t0/t1 con qualità, h0/h1, P, A, R, overflow/spill/leak flags, intervention_log_complete, method_hash, uncertainty, source_hash, revision, review. Stati VALID_CONDITIONAL, BOUNDED, UNKNOWN, CONFLICT; assenza di log non equivale a zero. Sommare E solo per intervalli disgiunti dello stesso recipiente e metodo, con revisioni riconciliate; per periodi mancanti esplicitare durata coperta. Non aggregare indiscriminatamente vaschette diverse.

## Software immediato (proposta)
24 scenari Python con interi/rational: giorni asciutti, pioggia, rabbocco, rimozione, overflow, intervalli sovrapposti, lacune, cambio area, revisioni fuori ordine e duplicati. Oracolo indipendente da generatore di bilanci; per completezza perfetta recuperare il valore sintetico esatto, per limiti verificare inclusione dell'oracolo; UNKNOWN per perdite non delimitate, nessuna somma doppia. Misurare copertura temporale, byte del riepilogo e errori di aggregazione.

## Hardware e sicurezza
2–3 vaschette, scala livello e bilancia o misurino indipendente, eventuale pluviometro di riferimento, 4–6 board, PC/logger. Testare prima versamenti/rabbocchi noti con acqua a temperatura ambiente; elettronica a bassissima tensione separata dall'acqua, contenimento, svuotamento e pulizia dopo le sessioni. Nessun ristagno non sorvegliato, nessuna automazione irrigua, nessuna allerta. Sul campo misurare ripetibilità, errore, durata, ricezioni e accettazioni applicative; niente conclusioni senza dati reali. Solo codici di siti autorizzati, nessun dato domestico/personale, autenticazione dei record e revisioni tracciabili.
## Novità
UC-191 riconcilia contatori di condotte, UC-335 infiltrazione, UC-439/446 precipitazioni, UC-425 converte livello in volume; qui l'obiettivo è isolare la perdita evaporativa da flussi entranti/uscenti e dichiararne la non identificabilità quando il bilancio è incompleto.
