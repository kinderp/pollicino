# UC-356 — Sensori scolastici sostituiti o scambiati: identità della postazione e validità delle misure

**Stato:** proposta documentale del 30 novembre 2026, nessun test o misura. Difficoltà media. PHY LoRa congelato, MAC, driver e firmware invariati.

## Problema e attori
Due sonde di temperatura misurano l'acqua in due contenitori didattici A e B. Durante manutenzione si scambiano connettori, oppure una sonda viene sostituita. Le letture possono essere numericamente plausibili e ben calibrate, ma attribuite al contenitore sbagliato. Docente manutentore, gateway, sonde, relay volontari, collector e revisore devono separare sensore fisico, porta logica e oggetto osservato.

## Perché PollicinoNet e scenario messinese
Il cambiamento di installazione è un evento piccolo ma essenziale e può arrivare dopo le misure. Store-and-forward consente di distribuire la nuova associazione e riesaminare le misure in attesa senza alterarne il dato originale. Laboratori di Milazzo e Rometta, eventualmente orti scolastici autorizzati a Venetico; relay degli studenti possono trasportare eventi e log senza GPS o itinerari. Nessuna copertura fra comuni assunta.
DISCOVERY: hint di configurazione/deployment sconosciuto; EXACT: osservazione, manifest di installazione, eventuale verifica fisica e revisione; SEMANTIC: attribuzione verificata, sospetta o sconosciuta.
LoRa: ID di campagna, piccoli eventi, richieste di manifest entro limiti attuali; BLE: configurazione e diagnostica locale; Wi-Fi/Internet/USB: storico, manifest e prove non personali; trasporto fisico: sonda e documentazione.

## Contratto proposto
Deployment={deployment_id, epoch, sensor_id, port_id, feature_id, valid_from, valid_to, clock_quality, calibration_ref, verification_ref, authority}. Observation={event_id, source, deployment_id, observed_at, clock_quality, value, unit, quality}. Prima di pubblicare la serie per feature verificare associazione, intervallo, autenticità e compatibilità. Conservare dati grezzi immutati; associazioni conflittuali o finestre temporali ambigue rimangono in quarantena. Un cambio non dimostrato non viene dedotto dal valore numerico. Correzioni versionate e riferite alle misure interessate; niente riscrittura silenziosa. Firma e seriale non provano il cablaggio fisico: serve riscontro indipendente.

## Software subito
Due contenitori e tre sensori virtuali, 120 osservazioni sintetiche; iniettare swap, sostituzione, cambio di porta, alias riusato, riavvio, due manifest incompatibili, duplicati e manifest tardivo. Confrontare associazione fissa per porta con associazione versionata verificata. Oracolo indipendente con mappatura e finestre temporali note; includere finestre ambigue volutamente non risolvibili. Misurare assegnazioni corrette, errate, sospese e risolte dopo evidenza.
**Accettazione:** nessuna attribuzione certa in assenza di associazione verificata; arrivi tardivi non modificano le osservazioni storiche, ma possono produrre una revisione motivata; nessun doppio conteggio di eventi. Distinguere simulazione della mappatura da misura fisica.

## Hardware
3–4 schede LoRa, due sonde identificabili, due contenitori con acqua a temperature ordinarie, riferimento termometrico, PC e scheda di cablaggio indipendente. Effettuare scambi deliberati e sicuri sotto supervisione, con elettronica isolata dall'acqua; verificare fisicamente quale sonda è in quale recipiente e registrare l'evento. Nessun intervento su impianti reali. Misurare errori di attribuzione e tempi di riconciliazione; nessuna pretesa di precisione non misurata.

## Privacy e sicurezza
Identificativi di apparati e luoghi autorizzati, nessuna abitazione, foto di persone o traccia dei relay. Manifest autenticati, revisioni e conflitti espliciti, accesso ristretto alle prove e quote. Non usare per allarmi reali.

## Originalità e riferimento
UC-031 conserva calibrazione; UC-113 gestisce manutenzione; UC-166 confronta strumenti; UC-330 registra spostamento della sonda di compostiera; UC-353 distingue saturazione. Qui il guasto specifico è **l'associazione errata fra sorgente fisica, canale e oggetto osservato**, anche con misura e calibrazione valide. [W3C/OGC SSN/SOSA 2023 edition](https://www.w3.org/TR/vocab-ssn-2023/) distingue Deployment e FeatureOfInterest; riferimento concettuale, non obbligo di implementare RDF.
