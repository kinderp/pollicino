# UC-398 — IoT: medie ponderate nel tempo con campionamento irregolare

**Stato (14 dicembre 2026):** proposta documentale, non implementata né testata. Difficoltà media software, medio-alta misura fisica. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema concreto
Un sensore di temperatura campiona più frequentemente quando cambia la misura. La media aritmetica dei valori può sovrarappresentare un breve episodio e sottorappresentare una lunga condizione stabile. Il destinatario offline ha bisogno di distinguere una media dei campioni da una media nel tempo.
Esempio sintetico: sotto un modello a gradino dichiarato, 20 °C per 50 minuti e 30 °C per 10 minuti danno (20*50+30*10)/60 = 21,67 °C, non 25 °C. Il modello non dimostra che la temperatura reale sia rimasta costante.

## Attori e scenario
Logger di due laboratori (Milazzo, Rometta), docente, collector a Venetico, 3–4 relay volontari durante spostamenti ordinari, verificatore indipendente. Ogni sensore mantiene le proprie finestre; nessuna fusione fra siti come se misurassero un unico ambiente. Nessuna copertura intercomunale presunta.

## Perché PollicinoNet e bearer
Il logger può inviare due somme anziché tutta la serie: area integrata e durata valida, con identificatori, unità e copertura. DISCOVERY per scoprire finestre disponibili; EXACT per preservare il record originale del riepilogo, non per affermare ricostruzione dell'intero segnale; SEMANTIC solo per visualizzazione. LoRa per riepiloghi compatti se ammessi, BLE per diagnostica, Wi-Fi/Internet o USB/SSD per serie complete.

## Riepilogo applicativo proposto
Schema: sensor_id, epoch, window [start,end), profile_hash, interpolation (step o trapezoid), max_gap, integral, valid_duration, unknown_duration, unit, interval_identity, evidence_hash. Per intervalli disgiunti e comparabili sommare numeratori e durate; media = integral / valid_duration. Usare aritmetica intera in unità fissate o razionale, raddoppiando il numeratore nel trapezio per rappresentare esattamente il fattore 1/2. Segmenti adiacenti: assegnare ogni intervallo fra due osservazioni a un unico segmento, con estremo di confine verificato; non contare due volte, non creare un intervallo se manca un estremo o cambia epoca. Non unire semplici totali quando finestre si sovrappongono parzialmente: recuperare una partizione disgiunta. Lacune oltre max_gap o senza copertura valida restano ignote; indicare durata coperta e totale. Valid_duration=0 -> UNKNOWN. Il risultato è esatto rispetto al modello e ai campioni codificati, non una misura esatta della realtà.

## Software da provare
24 serie sintetiche (campionamento denso/rado, discontinuità, gap, reboot, duplicati, overlap, segmenti fuori ordine). Oracle seriale con Python Fraction su intervalli ammessi, confrontare con riepiloghi distribuiti; anche baseline media semplice e serie grezza compressa. PASS: uguaglianza razionale per partizioni valide, nessun intervallo ignoto interpolato oltre regola, nessuna doppia somma e nessuna finestra incompleta promossa a completa. Misurare byte totali inclusi metadati e richieste di recupero.

## Hardware da provare
3–4 schede, due logger/PC, sonde di temperatura, riferimento indipendente a frequenza regolare, variazioni ambientali sicure e controllate. Confrontare modelli di integrazione con riferimento, copertura, ritardo e costo di comunicazione realmente misurati. Nessuna decisione termica automatica.

## Privacy e sicurezza
Solo ambiente didattico, no dati di persone o occupazione ricostruibile, identificativi di sito limitati, autenticazione dei report da validare, quote e deduplicazione con identificativi esatti. Nessuna affermazione metrologica non verificata.

## Distinzione e fonti
UC-035 tratta aggregati/sketch generici; UC-094 query storiche; UC-249 formato micro-fatti; UC-345 distingue energia cumulata e potenza campionata; UC-350 medie circolari; UC-395 massimi di finestre mobili. Qui il nuovo oggetto è la media temporale di campioni irregolari con integrale, durata valida e confini non sovrapposti, non una media di campioni o una ricostruzione energetica.
[InfluxDB timeWeightedAvg](https://docs.influxdata.com/flux/v0/stdlib/universe/timeweightedavg/) documenta un esempio di integrazione interpolata lineare; la policy sui gap qui proposta è distinta. [PollicinoNet](../pollicinonet.md). Nessun test eseguito.
