# UC-355 — Micro-lotti di capsule indipendenti con ricevute selettive

**Stato:** proposta documentale del 30 novembre 2026; nessuna implementazione o misura eseguita. Difficoltà media-alta. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema e attori
Un relay incontra un checkpoint per poco tempo e ha sei piccoli messaggi indipendenti per quel destinatario. Può essere utile raggrupparli a livello applicativo, ma se un messaggio è invalido, un ACK unico rischia di far perdere gli altri o di far credere che tutti siano accettati. Attori: sorgenti scolastiche, relay volontari, checkpoint, applicazioni destinatarie, osservatore indipendente. Esempio: tre micro-osservazioni ambientali, due richieste DNA e un avviso didattico pubblico, inizialmente tutti sintetici e nello stesso ambito autorizzativo.

## Perché PollicinoNet, scenario messinese e bearer
Il relay può conservare i singoli elementi durante contatti disgiunti e ritentare soltanto quelli ancora pendenti. Possibile laboratorio Milazzo, checkpoint autorizzati Rometta/Venetico con studenti che trasportano le schede nei normali spostamenti; nessun collegamento radio intercomunale presunto.
- LoRa: piccoli lotti o ricevute compatte **solo** se l'attuale interfaccia e budget lo consentono; altrimenti invii singoli. Nessun nuovo formato PHY/MAC, nessuna dimensione radio assunta.
- BLE: lotti locali e ricevute; Wi-Fi/Internet: lotti più grandi e log; USB/SSD: trasporto di code e log in sessioni esplicite.
- DISCOVERY: disponibilità e capability; EXACT: manifest, singoli oggetti e ricevute autenticati; SEMANTIC: motivo di rinvio o rifiuto, non prova di consegna.

## Contratto applicativo proposto
BatchManifest(batch_id, destination_scope, policy_epoch, ordered_items[{item_id, exact_hash, length}], expiry); ItemReceipt(batch_id, item_id, exact_hash, processing_attempt, decision, authority). Dimensioni e numero elementi limitati; stesso ambito autorizzativo; non unire oggetti che richiedono atomicità, dipendenze non soddisfatte o diverse policy. Ogni oggetto conserva identità, autenticità, expiry, idempotenza e livello di ricevuta UC-221. Un contenitore strutturalmente non valido viene rifiutato interamente; una voce ben delimitata e semanticamente rifiutata non deve annullare altre voci valide e indipendenti. Una ricevuta sintetica a bitmap è utilizzabile soltanto se legata al manifest esatto e all'autorità corretta; bit assente = UNKNOWN, non successo. Non liberare custodia sulla sola ricezione radio o del lotto. Registro persistente, retry limitato, rifiuti permanenti espliciti; timeout non è rifiuto.

## Software subito
Simulatore deterministico a 5 nodi, 36 capsule, 12 finestre di contatto logiche. Confrontare singoli invii, lotto con ACK globale (baseline volutamente ingenua) e lotto con ricevute per elemento. Iniettare schema errato, oggetto scaduto, hash errato, troncamento, ricevuta falsa o parziale, perdita ACK, crash tra commit e ACK, riordino e ripetizione. Misurare conteggio accettazioni uniche, retry, byte applicativi di controllo, coda residua e lavoro di parsing; nessuna conversione automatica in airtime o autonomia.
**Accettazione:** nessuna falsa accettazione o perdita di custodia; i membri validi di un lotto ben formato non vengono bloccati da un rifiuto indipendente; risultati assenti restano UNKNOWN; reinvio non duplica effetti. Baseline e politica devono usare gli stessi input e budget; riportare anche eventuale overhead superiore.

## Prova fisica
4–5 schede esistenti, 2 PC, ricevitore/log indipendente. Prima verificare API, dimensioni supportate e vincoli radio applicabili. Usare contatti A→B→C disgiunti (UC-321), confrontare singoli/lotti compatibili e registrare TX/RX disponibili, byte e ricevute app, tempo e coda residua. Se non entra nel budget LoRa usare BLE/Wi-Fi o singoli messaggi e dichiarare il fallback. Nessun risultato prima delle misure.

## Privacy/sicurezza
Dati pubblici fittizi, scope comuni, autenticazione delle ricevute per elemento, parser bounded, protezione replay, niente indirizzi personali o tracce degli studenti; evitare lotti che rivelino correlazioni tra richieste private. Nessun servizio urgente reale.

## Originalità e fonte
UC-343 seleziona elementi eleggibili, UC-249 compatta singole osservazioni con schema, UC-221 distingue accettazione da ricezione, UC-175 rende idempotenti i retry, UC-349 aggrega richieste dello stesso contenuto. Qui si raggruppano **oggetti diversi e indipendenti** mantenendo esiti selettivi sotto guasto. Riferimento analogico: [AWS SQS SendMessageBatch](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_SendMessageBatch.html), che espone risultati per voce anche in richieste con esito misto; non si propone SQS su LoRa.
