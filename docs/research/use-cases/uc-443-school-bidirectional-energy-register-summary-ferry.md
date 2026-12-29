# UC-443 — IoT: energia nei due sensi, non soltanto saldo netto

**Stato (29 dicembre 2026):** proposta documentale, non implementata né collaudata. Difficoltà media software, medio-alta per banco. [Indice](INDEX-2026-12-29.md) · [Catalogo](CATALOG.md). PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema e scenario
Un checkpoint alimentato da un emulatore di accumulo può ricevere energia in una fase e cederla in un'altra. Il saldo netto pari a zero non implica assenza di attività: 10 Wh entrati e 10 Wh usciti danno saldo zero, ma 20 Wh di scambio. Un saldo netto da solo non permette di ricostruire gli scambi nei due sensi. La quantità trasferita non è automaticamente una misura della capacità residua, delle perdite o dell'usura della batteria.

Attori: docenti, logger, misuratore bidirezionale di riferimento, carichi innocui, collector, 3–5 board, relay volontari. Banchi ipotetici a Milazzo e Venetico, report a Rometta, senza presupporre copertura. Nessun impianto di rete o batteria reale richiesti.

## Perché PollicinoNet e bearer
I campioni ad alta frequenza rimangono nel logger; due contatori cumulativi e qualità dell'intervallo sono piccoli e trasportabili in ritardo. DISCOVERY per manifest e intervalli disponibili, EXACT per riepilogo verificato, SEMANTIC per descrizione del bilancio. LoRa per riepiloghi e richieste di gap entro budget; BLE per ispezione; Wi-Fi/Internet per serie complete; SD/USB o trasporto fisico per dati di riferimento.

## Modello e rappresentazione
Definire verso positivo, porta fisica osservata, unità e profilo di misura. Per energia firmata e_i in intervalli disgiunti, E_in = somma(max(e_i,0)), E_out = somma(max(-e_i,0)), saldo = E_in - E_out, scambio lordo = E_in + E_out. La formula richiede incrementi che conservano il verso: un incremento già nettizzato attraverso inversioni non basta; usare registri direzionali separati o campionamento con limiti espliciti. In aritmetica intera (microWh), due contatori a 64 bit occupano teoricamente 16 byte, esclusi metadati, firma e overhead. Imporre limiti e rilevare overflow; non assumere compatibilità con un frame fisico.

Manifest: ID porta e orientamento, calibrazione, epoca/reset, unità, ID intervallo, inizio/fine e incertezza, completezza separata per direzione, registri cumulativi iniziali/finali e revisione. Sottrarre letture dello stesso registro/epoca soltanto con continuità verificata. Per segmenti disgiunti della stessa porta e profilo sommare separatamente; deduplicare per ID/epoch, non per uguaglianza dei valori. Sovrapposizioni e revisioni conflittuali richiedono riconciliazione prima del totale. Se un contatore manca, l'altro non lo ricostruisce dal solo saldo salvo ulteriori dati verificati. Uno zero verificato è diverso da UNKNOWN. Non aggregare indiscriminatamente porte in serie: si conterebbe lo stesso flusso più volte.

Esempio sintetico: A ha 10 Wh in ingresso e 10 Wh in uscita, B ha 0 e 0. Stesso saldo ma scambio lordo differente. Non è una misura elettrica.

## Software e criteri (proposti)
24 fixture con flussi positivi/negativi alternati, inversione convenzione, zero, perdita di un registro, gap, reset, rollover, duplicati, conflitti, unità e porte diverse. Oracolo centralizzato su incrementi direzionali noti; uguaglianza esatta con i contatori interi nel modello, saldo e lordo coerenti; nessun risultato completo con registri insufficienti. Confrontare byte applicativi con invio dei campioni e quantificare costo dei metadati. Non eseguito.

## Hardware, privacy e limiti
3–5 schede, banco didattico a bassissima tensione con emulatore bidirezionale commerciale adeguato, misuratore DC indipendente, PC/Pi. Supervisione docente, limiti di corrente, nessun collegamento alla rete elettrica, nessuna modifica o carica di batterie, nessun comando remoto. Prima validare orientamento, risoluzione e calibrazione; confrontare registri con riferimento in entrambi i versi e documentare incertezza, non promettere precisione. Misurare consegna, byte, ritardo e completezza. Pubblicare solo dati di banchi sintetici/educativi, non consumi domestici né abitudini. Integrità, autenticazione, accesso autorizzato e revisione delle misure separate.

## Distinzione e riferimenti
UC-345 tratta cumulati di consumo e potenza campionata con lacune; UC-052 coordina budget di energia; UC-292 riguarda autonomia solare; UC-191 confronta contatori idrici. Qui l'invariante è la conservazione separata delle due direzioni di attraversamento della stessa porta, non il saldo netto.
Riferimento tecnico: [separate import/export registers](https://www.eastrongroup.com/news/industry-news/how-does-bidirectional-energy-measurement-work-in-modern-energy-meters.html) (documentazione divulgativa del produttore; non validazione del banco DC).
