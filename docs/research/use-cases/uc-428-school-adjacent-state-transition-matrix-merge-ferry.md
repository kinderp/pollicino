# UC-428 — IoT/Romeo: matrice delle transizioni ricomponibile

**Stato (24 dicembre 2026):** proposta documentale, non implementata né collaudata. PHY LoRa congelato, MAC, firmware e driver invariati. [Indice](INDEX-2026-12-24.md) · [Catalogo](CATALOG.md).

## Problema, attori e scenario
Un sensore scolastico o Romeo campiona uno stato ogni secondo: F=fermo, M=movimento, P=pausa. Due sequenze con gli stessi conteggi per stato possono avere un numero diverso di cambi. Il logger invia blocchi in differita: A=[F,F,M], B=[P,M,M]. La transizione M→P avviene fra blocchi, non dentro uno dei due. I blocchi possono arrivare in ordine inverso.
Docenti, logger a bassa tensione o simulatore Romeo, collector, 3–5 board in laboratori autorizzati di Milazzo, Spadafora e Rometta. Relay degli studenti durante contatti disgiunti, senza tracciare spostamenti. Nessun comando di movimento remoto, nessuna misura di persone.

## Perché PollicinoNet / bearer
Se interessa il comportamento aggregato, è sufficiente una matrice di conteggi di coppie adiacenti e informazioni ai confini, non l'intera serie. LoRa per riepiloghi piccoli o hint entro budget, BLE/Wi-Fi per log e manifest, Internet opzionale, SD/USB o trasporto fisico per archivi. EXACT per il riepilogo serializzato verificato; il risultato non ricostruisce i campioni originali.

## Contratto candidato
Profilo congelato: stream/epoca, cadenza, enumerazione stati, indice del primo/ultimo campione, criterio di validità. Per un blocco conservare matrice N[i,j], estremi fisici (stato del primo e ultimo campione, oppure UNKNOWN), numero di coppie attese e valide, digest e revisione. Per blocchi contigui compatibili dello stesso stream, sommare le matrici e aggiungere una sola coppia (ultimo A, primo B) se entrambi noti. Se un estremo è ignoto, la coppia è ignota. Non saltare campioni mancanti. Un buco fra blocchi non è contiguità: contabilizzare coppie mancanti nel periodo atteso, non creare transizioni attraverso il buco. Sovrapposizioni e revisioni concorrenti richiedono disambiguazione prima dell'aggregazione; duplicati di trasporto non aumentano i conteggi. Per tre stati, 9 contatori uint32 = 36 byte numerici, esclusi estremi, metadati, autenticazione e overhead; verificare overflow. Le righe normalizzate descrivono frequenze empiriche condizionate alle coppie valide, non provano proprietà markoviane né dinamica continua.

## Software e criteri
24 fixture e enumerazione esaustiva di sequenze brevi su tre stati e UNKNOWN: partizioni contigue, lacune, riordino, duplicati, overlap, riavvio e cambio profilo. Confronto con scansione centralizzata sugli stessi campioni ammessi. Criteri: tutte le celle e denominatori coincidono, fusione associativa per partizioni contigue disgiunte, nessun salto su ignoti, zero divisione gestita, overflow rifiutato. Misurare payload completo vs log codificato e baseline compressa; nessuna conclusione di risparmio radio prima di misure.

## Hardware, privacy, difficoltà
3–5 schede, due PC/Pi, pulsanti o LED a bassa tensione e logger indipendente; Romeo opzionale su banco, senza attuazione remota. Generare sequenze note e poi confrontare log reali, consegne, byte e ritardi. Nessuna inferenza su abitudini personali; dati artificiali, autorizzazione e integrità del manifest come requisiti. Difficoltà media software, medio-alta per sincronizzazione e qualità fisica.

## Distinzione
UC-341 stima tempo ON/OFF da eventi incompleti; UC-420 ricostruisce massimo run sopra soglia; UC-407 conserva frequenze marginali. Qui si preserva la struttura ordinata delle coppie adiacenti multistato, non durata o distribuzione marginale.
