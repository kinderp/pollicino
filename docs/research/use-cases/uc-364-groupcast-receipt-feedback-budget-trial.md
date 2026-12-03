# UC-364 — Groupcast scolastico: ricevute differite senza tempesta di feedback

**Stato:** proposta del 3 dicembre 2026; non implementata né misurata. Difficoltà media nel simulatore, medio-alta nel banco. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema, attori e scenario Messina
Un checkpoint diffonde un unico avviso didattico di prova a più relay. Se tutte le schede cercano di confermare subito, il traffico di ritorno può consumare opportunità utili e superare il budget. Se sopprimiamo tutte le conferme, invece, non sappiamo chi ha davvero accettato l'avviso. Attori: emittente, checkpoint, 8 destinatari virtuali, collector e relay volontari. Prima prova in laboratorio a Milazzo; poi ipotetici checkpoint autorizzati a Rometta e Spadafora. I relay possono riportare ricevute in incontri successivi, senza GPS né tracciamento delle persone; nessuna copertura intercomunale presunta.

## Perché PollicinoNet e bearer
Lo store-and-forward consente di disaccoppiare consegna e raccolta delle conferme. DISCOVERY: manifest e richiesta di riparazione; EXACT: oggetto, autorità e ricevuta individuale autenticata; SEMANTIC: stato spiegabile, non prova di accettazione.
- LoRa: avviso compatto, richiesta di recupero, piccolo sottoinsieme di ricevute su richiesta, se supportato e autorizzato nel budget esistente.
- BLE/Wi-Fi: inventari e raccolta differita di ricevute; Internet opzionale per il collector; trasporto fisico: relay/USB con log autorizzati.

## Contratto applicativo proposto
Campaign(campaign_id, object_hash, audience_epoch, expiry, feedback_policy, max_feedback_per_window). Receipt(campaign_id, object_hash, ephemeral_recipient_alias, acceptance_level, receipt_id, authority); RepairNeed(campaign_id, object_hash, missing_part_or_object, scope, expiry).
Una richiesta di riparazione equivalente già autenticata può evitare un altro annuncio della stessa necessità, ma non eliminare la richiesta locale né attestare che un destinatario abbia ricevuto l'oggetto. La ricevuta positiva individuale resta persistente e raccolta a turni o al prossimo incontro. Nessuna conferma al posto di un altro destinatario. Duplicati idempotenti; timeout e silenzio = UNKNOWN, non successo. Eventuale roster di soli dispositivi di test, con epoca esplicita, è necessario per un denominatore di copertura; niente elenco di studenti. Quote globali/locali e stop locale; non sostituire né aggirare MAC o limiti radio.

## Software immediato (non eseguito)
Simulare 1 emittente, 8 destinatari, 2 relay, 12 campagne e finestre logiche disgiunte. Confrontare (A) intenzione di ACK immediato per ogni accettazione, solo simulata; (B) richieste di riparazione equivalenti aggregate e ricevute persistenti raccolte a turni su invito limitato; (C) raccolta differita su bearer ricco. Identici seed, oggetti e contatti. Iniettare perdita della richiesta di riparazione, destinatario che non sente gli altri, falsa ricevuta, crash dopo accettazione, scadenza, duplicati e cambio epoca. Misurare intenzioni e invii applicativi, byte di ritorno, ricevute esatte per destinatario entro scadenza, riparazioni irrisolte, ritardo e quota. Non convertire tali dati in airtime/PDR.
PASS: nessuna falsa copertura per silenzio/aggregazione, nessuna ricevuta persa silenziosamente al riavvio (oppure esplicito UNKNOWN se la persistenza non è verificata), nessuna richiesta pendente soppressa definitivamente senza scadenza o decisione, quote rispettate, denominatori dichiarati.

## Hardware necessario
4–6 schede esistenti, due PC e logger indipendente. Verificare API, profilo, antenna, frequenza, sottobanda, potenza e limiti applicabili prima di trasmettere. A banco usare turni applicativi autorizzati e numero di risposte limitato; il braccio ingenuo con risposte simultanee resta simulato, non provocare congestione radio. Misurare trasmissioni osservabili e tempi, byte utili, ricevute e stato persistente dopo contatti A→B→C. Registrare eventuale fallback. Nessuna prestazione asserita.

## Privacy e sicurezza
Avviso fittizio pubblico, token per campagna non collegabili tra campagne, autenticazione delle ricevute e scope, anti-replay, quote e log a breve conservazione. Non usare per allerta reale o contare presenze; non attribuire il silenzio a persone.

## Originalità e riferimento
UC-102 diffonde un oggetto e stima copertura; UC-265 isola sovrapposizione TX; UC-304 studia servizio a molti relay; UC-355 tratta esiti di più oggetti per un destinatario; UC-221 distingue accettazione da ricezione. Qui si isola il **costo del feedback molti-a-uno per lo stesso oggetto**, separando soppressione delle richieste di riparazione e conservazione delle prove individuali. Analogia: [RFC 5740, NORM, sez. 5.3 e 5.5.3](https://www.rfc-editor.org/rfc/rfc5740.html), che tratta il feedback multicast e richieste di ACK limitate; non si propone NORM su LoRa.
