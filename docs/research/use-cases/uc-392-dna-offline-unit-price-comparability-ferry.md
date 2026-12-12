# UC-392 — DNA: confronto offline delle offerte per quantità e unità comparabili

**Stato (12 dicembre 2026):** proposta documentale, non implementata né collaudata. Difficoltà media; medio-alta se si aggiungono promozioni condizionate. PHY LoRa congelato invariato. Pilot senza acquisti o pagamenti reali.

## Problema e user story
Tre laboratori cercano materiali di consumo per costruire kit didattici. Le offerte possono indicare 10 pezzi a 4 euro oppure 25 pezzi a 8 euro: il secondo prezzo totale è maggiore ma il costo per pezzo è inferiore (0,32 contro 0,40 euro). Se i materiali hanno specifiche diverse o l'offerta è scaduta, il confronto numerico non basta. Una rete intermittente può distribuire dati storici corretti ma ormai non attuali.
Come docente voglio confrontare offerte pubbliche o dimostrative omogenee senza richiedere Internet a ogni consultazione, distinguendo costo unitario, spesa minima effettiva e condizioni ignote.

## Attori e scenario messinese
Curatori di cataloghi scolastici, eventuali esercenti/cooperative aderenti in una fase successiva autorizzata, motore DNA, checkpoint, destinatari e relay volontari. Primo pilot con tre cataloghi inventati da classi a Milazzo, Venetico e Spadafora; nodi mobili inoltrano revisioni durante spostamenti normali, senza presumere collegamenti radio diretti. Nessuno studente deve visitare negozi o comunicare acquisti familiari.

## Perché PollicinoNet e bearer
Le variazioni di un'offerta sono piccole: identificativo prodotto/versione, quantità, prezzo totale, unità, condizioni e validità. La rete trasporta il riferimento alla revisione e le informazioni mancanti invece di replicare ogni catalogo.
- LoRa: hint e micro-record solo se rientrano nei vincoli applicativi esistenti; nessuna stima di airtime.
- BLE: scambio locale presso checkpoint; Wi-Fi/Internet: catalogo, manifest, eventuali immagini autorizzate.
- USB/QR e trasporto fisico: import locale di pacchetti verificati, con fallback esplicito.
- EXACT per record completi, autenticità e integrità da verificare separatamente; DISCOVERY è soltanto un riferimento. SEMANTIC non può inventare prezzi, quantità o sconti.

## Modello minimo e regole
offer_id, issuer_id, revision, product_spec_id, quantity (valore razionale positivo), unit, total_price_minor (centesimi interi), currency, mandatory_cost_status, condition, validity_interval, observation_time_quality, source_hash, status. Stati COMPARABLE, INCOMPARABLE, INCOMPLETE, HISTORICAL. Conversioni deterministiche solo tra unità compatibili, stesso prodotto/specifiche, valuta e base di costo. Confrontare frazioni esatte prima dell'arrotondamento; quantità zero o negativa non ammessa. Non confondere prezzo per confezione, per pezzo e prezzo complessivo per un bisogno: se servono 12 pezzi, due confezioni da 10 costano 8 euro; una da 25 costa 8 euro, in entrambi i casi con avanzo diverso. Prezzi condizionati, costi accessori ignoti o revisioni conflittuali non partecipano alla classifica semplice. Non inferire disponibilità né validità corrente in assenza di prova. Il rapporto unitario non è un ordine o una prenotazione.

## Software proposto (non eseguito)
Tre cache, 18 offerte sintetiche: confezioni differenti, unità incompatibili (pezzi/kg), specifiche diverse, valute diverse, zero, arrotondamenti, ritiro e revisioni fuori ordine, condizioni mancanti, budget e fabbisogno. Oracle a frazioni razionali, confronto con una classifica ingenua per prezzo totale. PASS: zero confronti approvati fra basi non omogenee, tutti i rapporti ammessi coincidono con l'oracle, zero offerte scadute/ignote presentate come correnti; nessuna autorizzazione di pagamento o disponibilità inventata. Registrare byte complessivi, tempo di riconciliazione, confronti utili e irrisolti. Non è un benchmark svolto.

## Hardware necessario
4–6 schede LoRa, 2–3 PC, cataloghi fittizi stampati o QR e due checkpoint scolastici. Disattivare Internet per il braccio LoRa, inviare aggiornamenti piccoli in finestre disgiunte, misurare completezza delle revisioni, byte/airtime se realmente osservabili, tempo alla vista coerente. Verificare successivamente eventuale fallback BLE/Wi-Fi come braccio separato. Nessuna affermazione su prezzo corrente, copertura, risparmio reale o adesione commerciale.

## Privacy e sicurezza
Cataloghi dimostrativi, emittenti autorizzati e firme applicative; anti-replay, quote e scadenze; nessun profilo di acquisto, posizione personale, indirizzo domestico, identificativo di minori o pagamento. Eventuali prezzi veri solo da fonti autorizzate, datati e attribuiti; niente raccolta occulta né monitoraggio di concorrenti. Non si attesta conformità legale del servizio.

## Differenza rispetto al catalogo
[UC-043](uc-043-opportunistic-local-exchange-reuse-marketplace.md) tratta matching e scambio; [UC-194](uc-194-scarce-asset-tentative-reservation-courier.md) prenotazione; [UC-272](uc-272-dna-bitemporal-opportunity-consistency-courier.md) coerenza temporale; [UC-369](uc-369-drill-supply-package-unit-conversion-reconciliation.md) conservazione di scorte fisiche tra colli e unità; UC-382 diritti di assegnazione. Qui si studia la normalizzazione economica delle offerte e la differenza tra costo unitario e costo effettivo del fabbisogno, senza gestione di stock o prenotazione. Riferimento concettuale: [Your Europe, confronto per unità](https://europa.eu/youreurope/citizens/consumers/unfair-treatment/unfair-pricing/index_en.htm); nessuna consulenza legale.

Torna al [catalogo](CATALOG.md) e all'[indice giornaliero](INDEX-2026-12-12.md).
