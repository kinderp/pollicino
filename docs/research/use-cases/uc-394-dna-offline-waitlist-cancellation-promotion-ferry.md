# UC-394 — DNA: lista d'attesa e riassegnazione offline di posti liberati

**Stato (13 dicembre 2026):** proposta documentale, non implementata né testata. Difficoltà medio-alta. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema, attori e scenario Messina
Un laboratorio di robotica a Milazzo ha sei posti dimostrativi prenotati; due richieste da Venetico e Rometta sono in attesa. Arriva una rinuncia mentre le sedi sono disconnesse. Due cache potrebbero promuovere autonomamente due persone per lo stesso posto o dare precedenza a una richiesta che vedono per prima solo a causa del ritardo di rete. Vogliamo recuperare il posto senza promesse doppie e senza confondere l'ordine di ricezione con l'ordine globale delle richieste. Attori: gestore adulto del laboratorio, sportelli locali, DNA per matching, richiedenti fittizi, 4–6 relay degli studenti. I relay portano piccoli eventi durante spostamenti normali, senza autorità di assegnazione.

## Perché PollicinoNet e bearer
Rinunce, richieste e offerte sono piccole; store-and-forward consente di farle arrivare anche quando i mittenti non sono online contemporaneamente. DISCOVERY per identificativi opachi e versioni, EXACT per eventi e manifest verificati, SEMANTIC per spiegare lo stato senza autorizzare accessi. LoRa per notifiche e richieste compatte entro budget; BLE per sportelli vicini; Wi-Fi/Internet o USB/trasporto fisico per log e cataloghi completi. Nessuna copertura intercomunale presunta.

## Modello applicativo proposto
Un solo gestore autorizzato per posto/epoca, con stato persistente e transizioni atomiche. Un annullamento è efficace solo dopo la registrazione del gestore; non basta una notifica inoltrata. Richieste con ID casuale, preferenze essenziali, versione, stato e round. Per ogni round definire in anticipo termine di raccolta, ordine deterministico (es. classe di priorità pubblica, poi sorteggio riproducibile con seed pubblicato dopo chiusura), fonte di tempo qualificata e gestione delle richieste tardive: round successivo o revisione esplicita, mai FIFO globale presunto. Se il gestore non può qualificare la chiusura, rinvia. L'offerta di un posto blocca temporaneamente quel posto, non è ancora una prenotazione confermata. Solo il gestore accetta la risposta correlata a quella offerta e alla sua epoca, entro scadenza verificata. Alla scadenza registra revoca prima di una nuova offerta; risposta tardiva non riattiva l'offerta. Ripartenza con stato durevole; se perduto, sospendere le assegnazioni.
Esempio fittizio: rinuncia a P3, offerta O1 al token A, O1 scade, O2 al token B. Una risposta tardiva a O1 non può occupare P3. La consegna del messaggio non dimostra l'accettazione dell'offerta.

## Software, prova fisica e criteri
Proposta: Python, 3 sportelli virtuali, 6 posti e 24 richieste sintetiche; duplicati, rinunce revocate o stale, offerte scadute, partizioni, crash tra scrittura e risposta, consegna fuori ordine, orologio non qualificato. Baseline: promozione ingenua da cache vs gestore singolo con eventi idempotenti. Oracle seriale sulle transizioni autorizzate: zero conferme contemporanee per posto/epoca, zero accettazioni dopo revoca, esiti riproducibili per insieme di richieste chiuso. Misurare separatamente posti inutilizzati, tempo a conferma, esclusioni tardive per sede e byte scambiati. Non promettere equità globale: i nodi disconnessi possono non raggiungere il round.
Hardware futuro: 4–6 schede, 2–3 PC, gettoni e posti fittizi; finestre di contatto controllate e registro indipendente. Misurare ricevute applicative, ritardi, round incompleti e costi radio reali; confronto senza LoRa su identico programma di contatti. Solo dopo prova locale valutare replica fra sedi.

## Privacy e sicurezza
Nessun nominativo, graduatoria scolastica, dato di salute, pagamento o profilo personale. Token opachi a vita breve, comunicazioni private autorizzate, autenticazione del gestore e degli eventi, anti-replay, quote e scadenze, log aggregati; nessun percorso degli studenti. Non usare per emergenze o prenotazioni reali finché non validato. Integrità EXACT non equivale ad autenticazione.

## Anti-duplicati e riferimento
UC-015/043 trattano inventario e matching, UC-194 la promessa esclusiva su un bene, UC-382 le quote numeriche, UC-388 i conteggi aggregati, UC-266 l'equità della distribuzione. Qui l'unità specifica è il ciclo rinuncia → offerta temporanea → accettazione o scadenza → promozione successiva, con round e ritardi espliciti. Riusare i contratti esistenti, non creare un protocollo parallelo.
Riferimento DTN: https://datatracker.ietf.org/doc/html/rfc9171 (consegna differita e distinzione rispetto all'elaborazione applicativa). Nessuna dichiarazione di conformità BPv7.
