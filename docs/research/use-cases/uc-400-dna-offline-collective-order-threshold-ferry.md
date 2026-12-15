# UC-400 — DNA: aggregare bisogni territoriali fino a una soglia comune

**Stato (15 dicembre 2026):** proposta documentale, non implementata né collaudata. Difficoltà medio-alta. PHY LoRa congelato, MAC, firmware e driver invariati. Nessun acquisto, pagamento, debito o ordine reale nel pilot.

## Problema e storia concreta
Tre laboratori necessitano di componenti identici: Milazzo 8, Venetico 7, Rometta 6. Un fornitore dimostrativo mette a disposizione un lotto solo se la domanda raggiunge 20 pezzi. Nessuna sede raggiunge la soglia da sola; insieme potrebbero farlo (21). Ma un messaggio duplicato non aumenta la domanda e una rinuncia tardiva di 6 pezzi può riportarla a 15. Il totale raccolto non equivale a un ordine autorizzato. Come docente voglio capire se convenga organizzare una richiesta collettiva, senza chiedere che le sedi siano online contemporaneamente e senza impegnare nessuno automaticamente.

Attori: curatori adulti di tre laboratori, coordinatore unico della campagna, DNA per matching e DNATrace come possibile storico degli eventi, checkpoint, 4–6 relay volontari. Gli studenti fanno circolare capsule sintetiche durante incontri ordinari; niente acquisti familiari, visite obbligatorie a negozi o percorsi registrati.

## Perché PollicinoNet; bearer
Una richiesta di quantità, una revoca o una proposta di lotto sono piccoli eventi che possono attendere il prossimo incontro. Store-and-forward significa conservare localmente l'evento e inoltrarlo quando compare un altro nodo; non occorre una connessione end-to-end.
DISCOVERY annuncia una campagna e la revisione disponibile; EXACT recupera eventi e manifest verificabili; SEMANTIC può produrre una spiegazione non vincolante. LoRa: hint e piccoli aggiornamenti entro budget misurato; BLE: sincronizzazione di prossimità; Wi-Fi/Internet: catalogo, manifest, firme e storico; USB/trasporto fisico: sincronizzazione o kit dimostrativi con ricevuta separata. Non assumere che le capsule intere entrino in un singolo frame.

## Regola applicativa proposta
Manifest: campaign_id, product_spec_hash, unit, threshold, max_qty, authority_id, epoch, deadline, terms_hash. Evento: campaign_id, opaque_site_id, revision, qty, status (PLEDGE/WITHDRAW), event_id, expiry, authorization. Revisione monotona per sede, persistente; una revoca più nuova prevale su un vecchio impegno. Conflitto a stessa revisione = UNKNOWN, non scegliere arbitrariamente. Il coordinatore persiste lo snapshot congelato e registra una sola decisione per epoca; in assenza di autorità raggiungibile non si finalizza.
- OPEN/PENDING: domanda in raccolta; totale osservato non necessariamente completo.
- THRESHOLD_CANDIDATE: almeno 20 unità comparabili nelle revisioni note, non promessa.
- REVIEW: coordinatore richiede riconferme legate alla versione esatta di condizioni e quantità, con scadenza; eventi tardivi o revoche note invalidano la proposta non chiusa.
- CLOSED_SIMULATED: esclusivamente decisione dimostrativa del coordinatore, con manifest e riconferme valide secondo una regola di chiusura esplicita; una revoca tardiva non riscrive il verbale e apre una revisione. Nessuna garanzia di rilevare revoche non consegnate; la chiusura è relativa allo snapshot e alle autorizzazioni ricevute.
- EXPIRED/UNKNOWN: condizioni scadute, incomplete o contraddittorie.
Il lotto fisico e una futura transazione economica restano fuori dal protocollo. Le quantità non sono diritti di spendita.

## Test software (proposto)
Python, tre sportelli virtuali, un coordinatore con log persistente, 24 tracce sintetiche: 8+7+6, duplicati, revoca 6, arrivo fuori ordine, unità non omogenee, cambio prezzo/termini, reboot, conflitti, due tentativi di chiusura, partizione oltre la scadenza. Oracle: replay delle revisioni per sede e decisioni valide del coordinatore. Baseline: somma ingenua di messaggi e un server sempre raggiungibile. PASS: duplicati non aumentano la quantità; revoche più nuove già ricevute non vengono sovrascritte; nessuna chiusura senza autorità e conferme valide secondo il profilo; incertezza mostrata, una sola chiusura per epoca. Registrare byte logici, byte applicativi effettivi, ritardi e casi pendenti; nessun vantaggio a priori.

## Hardware e privacy
4–6 schede, 2–3 PC, gettoni/kit di cartone, checkpoint autorizzati, due finestre disgiunte A→B→C e poi raccolta di ritorno. Misurare consegne applicative, tempo alla proposta/riconferma, duplicati, ritardi e budget radio del profilo esistente. Nessun dato di minori, identificativi di famiglie, prezzi personali, posizione o pagamenti; autenticazione degli emittenti, controllo replay, quote e retention breve da validare. Aggregati di piccoli gruppi non automaticamente anonimi; usare solo siti e dati fittizi.

## Anti-duplicati
UC-043 abbina domanda/offerta; UC-194 prenota un bene scarso; UC-284 cerca cicli di permuta; UC-338 completa kit da biblioteche; UC-382 conserva un limite massimo globale; UC-392 confronta prezzi unitari (accenna a promozioni condizionate); UC-394 riassegna posti. Qui la nuova funzione è **soglia minima collettiva fra sedi, impegni revocabili e decisione vincolata a uno snapshot di riconferme**, non un nuovo marketplace indipendente. Estensione applicativa da discutere, non contratto approvato. Vedi [catalogo](CATALOG.md) e [indice](INDEX-2026-12-15.md).
