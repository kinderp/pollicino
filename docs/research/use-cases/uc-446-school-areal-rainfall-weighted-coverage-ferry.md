# UC-446 — IoT: pioggia areale ponderata con copertura esplicita

**Stato (30 dicembre 2026):** proposta documentale, non implementata né collaudata. Difficoltà media software, medio-alta per misura ambientale. PHY LoRa congelato, MAC, firmware e driver invariati. [Indice](INDEX-2026-12-30.md) · [Catalogo](CATALOG.md).

## Problema e valore
Tre pluviometri scolastici misurano pioggia diversa. La media aritmetica attribuisce lo stesso peso a ciascuno, anche se rappresentano aree differenti. Se una stazione non consegna il riepilogo, non possiamo assumere pioggia zero né cambiare silenziosamente l'area studiata.

Esempio fittizio: aree rappresentative con pesi 0,2/0,3/0,5 e pioggia 10/20/40 mm. Media areale nel modello = 0,2*10+0,3*20+0,5*40=28 mm (media semplice 23,33 mm). Se l'ultima misura manca, conosciamo 8 mm di contributo ponderato e 50% di copertura; la media condizionata alla parte osservata è 16 mm, non la media del territorio. Se un limite esterno giustificato di 0–60 mm vale per la stazione mancante, l'intervallo teorico è [8,38] mm; altrimenti niente limite superiore finito dedotto dai dati. Nessun valore è un dato meteorologico reale.

## Attori e scenario
Docenti di informatica/geografia/scienze, tre stazioni fisse autorizzate fra costa tirrenica e area collinare dei Peloritani, revisore, collector e 4–6 board. Iniziare con una mappa artificiale, poi siti scolastici candidati a Milazzo, Venetico e Rometta; non sono un bacino idrografico già definito. Relay volontari raccolgono report durante incontri successivi. Non presumere copertura radio intercomunale.

## Perché PollicinoNet e bearer
Un piccolo record di precipitazione per finestra e stazione può bastare per il calcolo, lasciando localmente la serie dettagliata. LoRa: ID finestra, stazione e riepilogo entro budget; BLE: manifest e piccoli dati; Wi-Fi/Internet: mappe, profili e serie complete; USB/SD o trasporto fisico per evidenze. DISCOVERY individua dati mancanti, EXACT verifica i record, non ricostruisce tutte le misurazioni; SEMANTIC solo grafici/spiegazioni.

## Modello candidato
Manifest immutabile con area/stazioni, geometria e pesi non negativi con somma 1, metodo (pesi prefissati o poligoni di Thiessen calcolati offline e ritagliati sul dominio), finestra [inizio,fine), unità, calibrazione, qualità minima e eventuali limiti esterni giustificati. Riepilogo: station_id, epoch, window, manifest_hash, revision, rain_depth, quality, evidence_hash. Una sola revisione valida per stazione e finestra; conflitti, unità incompatibili e copertura parziale restano ignoti. Non sommare due stazioni come se fossero segmenti della stessa serie; deduplicare e ricalcolare dopo revisioni. Riportare S=sum(w_i*p_i) osservato, C=sum(w_i) osservato, S/C se C>0 esplicitamente condizionato e intervallo a dominio fisso se i limiti sono giustificati. Con tutte le misure valide, S è esatto rispetto al modello di pesi, non la vera pioggia continua. Variazioni di rete richiedono un nuovo manifest e non confronti silenziosi. Includere incertezza strumentale nei limiti quando disponibile; Thiessen non corregge automaticamente orografia o bias.

## Software e criteri proposti
24 scenari con pesi non uniformi, stazioni mancanti, zero misurato, duplicati, revisioni, conflitti, epoch/finestre diverse e cambi di geometria. Usare Fraction o interi scalati per confrontare con l'oracolo centralizzato; verificare che la media completa coincida e che i limiti contengano tutte le completazioni ammissibili. Mai chiamare 0 una misura assente. Non eseguito.

## Hardware e sicurezza
Tre pluviometri e logger, strumenti di riferimento e 4–6 board. Misurare accumuli comparabili, qualità/calibrazione, copertura temporale e ponderata, byte, ritardi e completezza; confronto con stazione indipendente dove autorizzato. Postazioni sicure senza accessi a corsi d'acqua o durante condizioni pericolose; nessuna allerta o decisione operativa di protezione civile. Solo coordinate di stazioni istituzionali autorizzate, nessuna posizione individuale, autenticazione dei report e controllo versioni.

## Distinzione
UC-144 eventi di crescita rapida; UC-302/366/439 qualità/calibrazione dei singoli pluviometri; UC-398 medie nel tempo. Qui aggregazione nello spazio a dominio fisso con contributi mancanti. Riferimento NOAA/NWS: https://www.weather.gov/abrfc/map (media areale e pesi di Thiessen).
