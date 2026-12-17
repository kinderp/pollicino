# UC-406 — DNA: oggetti smarriti senza tag e restituzione con verifica riservata

**Stato (17 dicembre 2026):** proposta documentale, non implementata né testata. Difficoltà media-alta. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema concreto
Una calcolatrice viene ritrovata in una scuola di Milazzo, ma chi l'ha persa frequenta un'attività anche a Venetico. L'oggetto non ha tag BLE, QR preassegnato o identità digitale. Pubblicare tutte le sue caratteristiche facilita richieste opportunistiche; trattare il primo richiedente come proprietario rischia una restituzione indebita. DNA potrebbe far incontrare una richiesta e un annuncio minimali, lasciando a un custode autorizzato la verifica privata e il rilascio materiale.

## Attori e scenario Messina
Tre sportelli scolastici ipotetici (Milazzo, Venetico, Rometta), custode fisico, richiedenti fittizi, moderatore docente e 4–6 relay volontari. Usare soltanto oggetti dimostrativi di proprietà della scuola. I relay conservano e inoltrano annunci durante spostamenti ordinari; niente percorso personale, incontro privato fra minori o copertura intercomunale presunta.

## Perché PollicinoNet e bearer
- DISCOVERY: categoria generica, codice temporaneo e zona grossolana del punto di ritiro autorizzato.
- EXACT: manifest, richiesta riservata, revisione e ricevuta di restituzione verificati separatamente. Una corrispondenza non dimostra proprietà.
- SEMANTIC: spiegazione dello stato senza rivelare gli elementi riservati.
- LoRa: annunci, aggiornamenti e token di rendezvous soltanto entro budget esistente; BLE/QR: verifica locale al banco; Wi-Fi/Internet: eventuali dossier cifrati; USB/trasporto fisico: dossier autorizzato e bene reale. Non trasferire foto dettagliate via LoRa.

## Modello applicativo proposto
FoundNotice(notice_id, category, public_zone, authority, expiry, revision, state); PrivateClaim(claim_id, notice_id, recipient_authority, encrypted_evidence_ref, expiry); Decision(claim_id, notice_id, revision, authority, outcome); Handover(notice_id, decision_id, unique_receipt, revision).
Stati: FOUND, CLAIM_PENDING, REVIEW_REQUIRED, RELEASE_AUTHORIZED, RETURNED, EXPIRED. Il custode unico verifica privatamente dettagli non pubblici, eventuale documentazione e possibili rivendicazioni concorrenti. Una descrizione coincidente è solo un indizio. Il rilascio avviene localmente con controllo persistente della decisione corrente; duplicati non provocano un secondo rilascio. Se non c'è autorità raggiungibile, la richiesta rimane pendente. Nessun meccanismo automatico per decidere controversie o provare la proprietà.

## Software immediato
Tre sportelli simulati con SQLite e 12 oggetti artificiali; 24 sequenze con richieste concorrenti, duplicati, revoca, riavvio, messaggio vecchio dopo restituzione e prove mancanti. Confrontare con bacheca pubblica ingenua. Accettazione: zero rilascio senza decisione valida, zero doppio rilascio negli scenari conformi al custode unico, nessun dettaglio privato nei log relay e nessuna promozione automatica di un match a proprietà. Misurare byte, ritardo di risoluzione e richieste pendenti; non sono risultati già ottenuti.

## Hardware reale e sicurezza
4–6 schede con firmware congelato, 2–3 PC, etichette inventario locali e oggetti innocui; una sessione in aula, poi due checkpoint autorizzati con finestre disgiunte. Verificare ricevute applicative e ritardi, misurare traffico e mancati recapiti. Usare cifratura/autenticazione standard per il dossier, quota e scadenza, nessun dato anagrafico, foto di persone, seriale completo pubblico o password. Non pubblicare hash non salati di dettagli indovinabili; accesso e conservazione limitati. Non dichiarare anonimato o sicurezza già dimostrati.

## Anti-duplicati
[UC-050](uc-050-pseudonymous-lost-found-encounter-trail.md) cerca avvistamenti di un bene già taggato; [UC-043](uc-043-opportunistic-local-exchange-reuse-marketplace.md) abbina offerte e bisogni di beni; [UC-365](uc-365-dna-offline-cross-branch-library-return-custody.md) chiude prestiti identificati. Qui il bene non è preidentificato, il match è deliberatamente incompleto e il rilascio richiede verifica riservata del custode. Nessuna nuova regola del core.
