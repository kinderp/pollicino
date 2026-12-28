# UC-440 — DNA/DNATrace: prestito di kit con parti riutilizzabili e consumabili

**Stato (28 dicembre 2026):** proposta documentale, non implementata né collaudata. Difficoltà medio-alta. [Indice](INDEX-2026-12-28.md) · [Catalogo](CATALOG.md). PHY LoRa congelato, MAC, driver e firmware invariati.

## Problema concreto
Un laboratorio presta un kit di elettronica contenente una breadboard identificata, dieci resistenze e dieci cartoncini da consumare durante un esercizio. La restituzione della scatola non dimostra che il kit sia pronto per un nuovo prestito: la breadboard deve essere restituita e controllata, mentre i cartoncini utilizzati sono consumo autorizzato, non oggetti smarriti. Anche una restituzione parziale può essere legittima ma non rende il kit completo.

Esempio fittizio: una breadboard rientra integra; 8 cartoncini sono consumati con conferma, 2 restituiti; le 10 resistenze non risultano ancora verificate. Nessun ammanco dei cartoncini, 10 resistenze in sospeso. Il prossimo kit richiede un reintegro dei cartoncini e verifica delle resistenze.

## Attori, scenario e bearer
Biblioteche dei kit e laboratori maker ipotetici a Milazzo, Spadafora, Venetico e Rometta, coordinatore adulto, proprietario del kit, punto ricezione, revisore, 4–6 schede, relay degli studenti. DNA individua richieste di kit pronti e ricambi; DNATrace può rappresentare la storia autorizzata del bene, non degli spostamenti di persone. PollicinoNet consegna in differita piccoli eventi di consegna/consumo/restituzione/reintegro/controllo senza presumere che il contenitore fisico e il messaggio viaggino insieme.
LoRa: hint e stati minimi entro budget; BLE: scambio presso banco; Wi-Fi/Internet: manifest e ricevute integrali; QR/USB e trasporto fisico controllato per etichette, parti e ricevute. Nessun link radio diretto tra comuni presunto.

## Contratto applicativo proposto
- Manifest di versione: tipo RETURNABLE (identità fisica univoca o quantità per classe), CONSUMABLE (unità e quantità autorizzata), requisiti per il prossimo prestito.
- Eventi autenticati, identificativi unici, revisioni, epoca del prestito e riferimento alla specifica riga; deduplicare per evento, non per contenuto. Solo responsabile autorizzato conferma consumo o verifica fisica; nessuna auto-approvazione da un relay.
- Per ogni riga: consegnato = restituito verificato + consumo autorizzato + non ancora riconciliato, con eventuali danni separati come stato della parte restituita. Valori negativi, consumi di RETURNABLE, revisioni concorrenti e sovraconteggi => CONFLICT, non compensazione automatica.
- Il prestito può essere CLOSED solo a riconciliazione verificata e secondo policy; READY_FOR_NEXT è distinto e richiede inventario, reintegro e verifica di condizione. Un kit CLOSED non è necessariamente READY_FOR_NEXT.
- Il coordinatore unico decide nel pilot; durante partizione nessun relay promette disponibilità esclusiva. UNKNOWN per ricevute mancanti, non sanzioni né addebiti.
DISCOVERY per disponibilità indicativa/ricambi, EXACT per manifest/eventi verificati, SEMANTIC per descrizioni non autoritative.

## Software (proposto)
24 scenari Python/SQLite: restituzione parziale, consumo legittimo, consumo non autorizzato, doppia ricevuta, nuovo prestito in epoca sbagliata, danno, reintegro, correzioni e conflitto offline. Oracolo di inventario centralizzato con medesima policy. Accettazione: nessun doppio accredito, nessuna disponibilità prima di verifica/reintegro, nessun consumo di parte riutilizzabile senza cambio di policy autorizzato. Misurare numero/byte eventi, ritardo di riconciliazione, richieste residue rispetto a trasferimento dell'intero inventario.

## Hardware (successivo)
Due banchi e tre gruppi di cartoncini, scatole, componenti inerti, etichette QR, due PC e 4–6 board. Un custode indipendente conta fisicamente ogni parte e firma la verifica di laboratorio; confrontare registro digitale con inventario fisico. Test con relay fra incontri disgiunti, senza coinvolgere beni personali, strumenti alimentati o oggetti pericolosi. Nessun test eseguito.

## Privacy e sicurezza
Token sintetici di prestito, nessun nominativo o profilo economico di minori, nessun contatto diretto tra utenti, niente pagamenti/debiti/sanzioni. Cifratura per dati riservati, autenticazione a livello applicativo, scadenze e antireplay; i relay trasportano senza autorità di inventario. Non pubblicare hash stabili di ricevute private.

## Anti-duplicati
[UC-365](uc-365-dna-offline-cross-branch-library-return-custody.md): deposito presso altra biblioteca e chiusura del prestito; [UC-377](uc-377-dna-assembled-kit-component-lot-impact-ferry.md): provenienza componenti/lotti; [UC-369](uc-369-drill-supply-package-unit-conversion-reconciliation.md): colli/unità; [UC-338](uc-338-dna-offline-school-book-kit-completion-ferry.md): composizione kit; [UC-194](uc-194-scarce-asset-tentative-reservation-courier.md): prenotazione esclusiva. Qui la differenza è riconciliare il **consumo autorizzato**, la restituzione degli elementi durevoli e la nuova prontezza del kit come stati indipendenti.
