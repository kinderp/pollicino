# UC-403 — DNA: prenotazione congiunta di laboratorio e strumenti in una fascia oraria

**Stato (16 dicembre 2026):** proposta documentale, non implementata o collaudata. Difficoltà medio-alta. PHY LoRa congelato, MAC, firmware e driver invariati. Nessun orario scolastico reale modificato.

## Problema, attori e scenario Messina
Tre scuole organizzano una sessione di robotica. Per svolgerla servono contemporaneamente un laboratorio, un oscilloscopio e un kit. Una cache vede il laboratorio libero 10–12, lo strumento 11–13 e il kit 10–11:30. L'intersezione è 11–11:30, ma una sessione da un'ora non entra. Anche se l'intersezione fosse sufficiente, un'altra richiesta potrebbe occupare lo strumento mentre la cache è scollegata. Confermare separatamente ogni risorsa produce prenotazioni inutilizzabili.

Attori: curatori adulti a Milazzo, Venetico e Rometta, coordinatore unico autorizzato per il pilot, DNA come motore di matching, DNATrace come possibile storico, checkpoint e 4–6 relay degli studenti. Gli studenti portano richieste e revisioni sintetiche, non calendari nominativi. Il laboratorio può essere una risorsa virtuale in aula, senza spostamenti aggiuntivi.

## Perché PollicinoNet e bearer
Store-and-forward: una richiesta è conservata e inoltrata al prossimo contatto; le sedi non devono essere online insieme. DISCOVERY per ID opaco, revisione e richieste; EXACT per calendari di disponibilità, proposte e decisioni firmate; SEMANTIC soltanto per spiegazioni. LoRa: hint e piccoli stati entro budget misurato; BLE: sincronizzazione vicina; Wi-Fi/Internet: calendari, firme, storico; USB o trasporto fisico: pacchetti autorizzati. Non si presume copertura radio fra comuni o capienza di un intero manifest in un frame.

## Regola applicativa proposta
Richiesta: id, durata, risorse/tipi, eventuale tempo di preparazione, finestra, revisione, scadenza, autorità. Disponibilità: resource_id, revision, intervalli UTC semiaperti [inizio,fine), fonte, expiry. Solo intervalli validi e completi; silenzio o cache scaduta = UNKNOWN, non libero. L'intersezione deve contenere tutta la durata e i buffer espliciti. Gli intervalli adiacenti non si sovrappongono, salvo buffer. Orari locali ambigui vanno risolti prima del calcolo.
CANDIDATE non è una prenotazione. Il coordinatore unico del pilot possiede il registro autorevole di tutte le risorse demo e, in una singola transazione persistente, ricontrolla revisioni e conflitti, registra tutte le risorse o nessuna. Non promuovere conferme parziali. Duplicati idempotenti, annullamento/versione monotona, recupero dopo crash; i relay non possono concedere diritti. Se le risorse dipendono da autorità indipendenti, non promettere atomicità offline: fuori scope finché non esiste un protocollo approvato. Stati: UNKNOWN, NO_COMMON_SLOT, CANDIDATE, CONFIRMED_BY_AUTHORITY, CANCELLED. L'assenza dell'autorità riduce disponibilità del servizio ma non giustifica doppie assegnazioni.
Contesto: iCalendar RFC 5545, https://www.rfc-editor.org/rfc/rfc5545.html (free/busy e periodi; non fornisce da solo atomicità).

## Software subito (proposto)
24 tracce deterministiche su tre cache e un coordinatore SQLite simulato: sovrapposizioni, intervalli adiacenti, buffer, cambio di revisione, richieste concorrenti, duplicati, annullamenti tardivi, reboot prima/dopo commit e perdita della ricevuta. Oracle centralizzato: intersezione e registro serializzato. PASS: nessuna conferma senza durata completa, nessun conflitto sulla stessa risorsa e nessuna prenotazione parziale persistita. Misurare byte, ritardo di conferma, richieste pendenti e falsi candidati da cache; distinguere liveness da sicurezza.

## Hardware, privacy e limiti
4–6 schede, 2–3 PC, gettoni e calendario fittizio. In aula, far incontrare A→B e poi B→C senza contatto diretto A→C; misurare consegne applicative, byte, ritardi e riconciliazione, confrontare con sincronizzazione diretta quando disponibile. Checkpoint autorizzati e relay volontari durante spostamenti ordinari; no GPS, nominativi, orari personali, pagamenti, prenotazioni operative. Autenticazione dell'autorità e integrità del manifest, ID opachi, minimizzazione, scadenze, autorizzazioni distinte dalla mera integrità. Verificare limiti radio locali prima di ogni prova. Nessuna misura fisica dichiarata.

## Distinzione e collegamenti
[UC-015](uc-015-partition-tolerant-resource-ledger.md) tratta inventari, [UC-194](uc-194-scarce-asset-tentative-reservation-courier.md) un bene esclusivo, [UC-272](uc-272-dna-bitemporal-opportunity-consistency-courier.md) la coerenza temporale dei fatti, UC-382 quote fungibili, UC-400 soglie collettive. Qui il nuovo gate è il commit congiunto di più risorse esclusive per tutta la durata, non l'inferenza di una coincidenza temporale. Non è un nuovo contratto di rete.
