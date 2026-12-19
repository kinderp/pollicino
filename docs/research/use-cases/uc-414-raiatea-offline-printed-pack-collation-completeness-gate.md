# UC-414 — Raiatea: completezza e ordinamento delle dispense stampate offline

**Stato (19 dicembre 2026):** proposta documentale, non implementata né collaudata. Difficoltà media. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema concreto
Un PDF di 8 pagine è arrivato integro a una biblioteca scolastica, ma il fascicolo stampato contiene le pagine 1,2,3,4,4,6,7,8. Il numero di pagine è corretto, manca la 5; un altro fascicolo può avere retro capovolti, pagine fuori ordine o una copia di una diversa revisione. EXACT del PDF non prova che la copia fisica sia completa e utilizzabile. Il sistema deve indicare quali pagine recuperare e lasciare al responsabile la verifica materiale.

## Attori e perché PollicinoNet
Autore, Raiatea, cache, responsabile stampa e revisore, biblioteca/sportello, relay volontari. Milazzo prepara una dispensa pubblica fittizia; a Venetico e Rometta si assemblano fascicoli locali. Relay studenti portano richieste di pagine mancanti e ricevute di controllo in contatti successivi senza percorsi personali. Non si presume copertura radio diretta. DISCOVERY per identificare versione/pagina; EXACT per PDF o artefatto pagina derivato con proprio hash; SEMANTIC per anteprima, non per dichiarare fascicolo verificato.

## Record e bearer
Manifest sorgente con hash PDF, revisione, profilo di stampa esplicito (fronte/retro, ordine, blank intenzionali, copie, orientamento previsto), elenco ordinato di posizioni con ID pagina e riferimento a eventuale artefatto di ristampa. Un codice pagina non prova il contenuto stampato: revisore verifica visivamente leggibilità, orientamento e corrispondenza con riferimento. Una ristampa da pagina estratta è un artefatto derivato, non necessariamente bytes del PDF originale. LoRa: piccoli elenchi/bitmap di posizioni mancanti, manifest hint e ricevute; BLE/Wi-Fi/Internet: PDF e pagine; USB/carta: trasporto fisico. Richiedere il manifest completo se il riferimento non è risolto, nessuna dichiarazione su un fascicolo non osservato.

## Software subito
12 fixture sintetiche con copie multiple, pagina mancante sostituita da duplicato, ordine invertito, revisione mista, blank intenzionale, retro errato, codice leggibile con corpo illeggibile simulato, log incompleto. Modello di sequenza attesa vs osservata, ricevute idempotenti e tre cache con aggiornamenti tardivi. PASS: nessun fascicolo dichiarato verificato con posizioni o revisione errate oppure osservazioni mancanti; distinguere DIGITAL_EXACT, PHYSICAL_UNCHECKED, PHYSICAL_INCOMPLETE e PHYSICAL_REVIEWED (solo per controlli dichiarati). Misurare byte di richieste mirate e ristampe rispetto a invio/ristampa integrale, incluse evidenze. Nessuna garanzia di verifica automatica dell'intero testo o accessibilità.

## Hardware
4–5 schede LoRa, due PC, stampante, fascicoli numerati fittizi, scanner/camera opzionale su banco, controllo umano indipendente. Preparare errori noti e confrontare esiti con inventario fisico; misurare pagine ristampate, tempo alla verifica e consegne effettive. Non usare verifiche scolastiche riservate, dati personali o fascicoli di emergenza reali.

## Privacy e sicurezza
Nessun nominativo, voto, orario personale o associazione copia-studente; solo ID di fascicolo di prova, materiale pubblico autorizzato; evitare immagini di persone. Manifest e ricevute autenticati come requisito, no riutilizzo di ricevute su altra copia o revisione, cancellare scansioni non necessarie.

## Novità
UC-360 gestisce errata corrige dopo distribuzione, UC-320 richiesta cartacea, UC-266 disponibilità digitale entro scadenza, UC-397 interpretazione di griglie cartacee. Qui la versione digitale può essere già corretta: il problema è la composizione fisica del singolo fascicolo e la riparazione mirata. Riferimento: [RFC 8011 §5.3.18](https://www.rfc-editor.org/rfc/rfc8011.html) distingue contatori di impressioni e fogli; i contatori non sono una prova della collazione verificata di questo caso.

[Catalogo](CATALOG.md) · [Indice 19 dicembre](INDEX-2026-12-19.md).
