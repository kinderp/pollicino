# UC-366 — IoT: pioggia assente o pluviometro ostruito?

**Stato:** proposta del 3 dicembre 2026; non implementata né misurata. Difficoltà media software, medio-alta per verifica fisica. PHY LoRa congelato, MAC, driver e firmware invariati.

## Problema e scenario Messina
Una stazione scolastica registra zero impulsi per ore. Può non aver piovuto, oppure l'imbuto può essere ostruito e l'acqua non raggiungere la vaschetta basculante. La rete può avere consegnato correttamente tutti i record e la misura essere comunque non rappresentativa. Attori: due laboratori, pluviometro a impulsi, recipiente graduato o bilancia di riferimento, logger, manutentore/docente, collector e relay volontari. Ipotetiche postazioni autorizzate a Milazzo, Venetico e Rometta: il verbale di manutenzione può arrivare dopo i record IoT e modificare il loro stato di qualità. Inizialmente soltanto banco con acqua pulita e strumento didattico; non usare un pluviometro operativo, né simulare allerte reali.

## Perché PollicinoNet e bearer
LoRa può trasportare piccoli contatori e stati di ispezione; la prova fisica e i log estesi possono seguire in incontri successivi. DISCOVERY: controllo di qualità disponibile; EXACT: campagna, installazione, intervallo, evidenza e revisione; SEMANTIC: sospetto o qualità ignota, mai certificazione di assenza di pioggia.
- LoRa: conteggio e riferimento a ispezione/revisione, se compatibili col profilo.
- BLE: diagnostica/logger; Wi-Fi/Internet: serie e fotografie autorizzate; USB/SD o trasporto fisico: log e strumenti.

## Modello minimo e invarianti
Observation(event_id, station_alias, deployment_epoch, interval, counter_epoch, tip_count, completeness, calibration_ref); Check(check_id, station_alias, deployment_epoch, observed_at, type, reference_input, observed_tips, residual_water_or_flow_evidence, condition, evidence_hash, reviewer); QualityRevision(revision_id, target_interval, checks, rule_version, state).
Stati: COUNT_VALIDATED (conteggio coerente con log, non automaticamente precipitazione valida), QUALITY_PENDING, POSSIBLE_OBSTRUCTION, MAINTENANCE_EXCLUDED, CHECKED_FOR_SPECIFIED_TRIAL, UNKNOWN. Una verifica posteriore di ostruzione non prova quando è iniziata: marcare come sospetto l'intervallo plausibile dalla precedente verifica documentata, con limiti espliciti e senza retrodatazione certa. Una prova positiva vale solo per configurazione e istante/condizioni specificati; non certifica tutta la serie precedente. Separare impulsi durante versamento di prova da pioggia osservata. Conservare raw e non correggere quantità storiche senza riferimento indipendente adeguato. Nessun zero inserito in caso di dati mancanti.

## Software subito (non eseguito)
Tre postazioni sintetiche, 12 sessioni, ciascuna con intervalli asciutti, impulsi di pioggia artificiali, prova acqua nota e controlli. Iniettare blocco parziale/totale fittizio, accumulo e scarico tardivo, conteggio corretto ma sensore guasto, record di manutenzione fuori ordine, duplicati, controllo assente, confusione fra impulsi di test e pioggia e cambio installazione. Oracolo indipendente dei volumi e dei tempi artificiali. PASS: nessuna assenza di pioggia affermata da zero impulsi non qualificati, nessun impulso di prova contato come evento ambientale, nessuna data di inizio blocco inventata, revisione conservata anche dopo riordino. Metriche: intervalli incerti correttamente marcati, falsi stati di qualità e ritardi applicativi.

## Hardware
3–4 schede, pluviometro didattico, recipiente graduato o bilancia, vassoio e logger, due PC. Protocollo supervisionato a bassa tensione, elettronica asciutta; confronto appaiato di imbuto libero e restrizione removibile innocua in banco, portata/volume di riferimento controllati, conteggi, tempo, residuo d'acqua, ispezione prima/dopo; ripetere a condizioni dichiarate e non danneggiare lo strumento. Nessuna alterazione di stazioni reali, nessuna attività in maltempo. Verificare budget e configurazione radio prima dell'invio dei riepiloghi. Solo misure reali potranno indicare quanto sia rilevabile un'ostruzione e con quali limiti.

## Privacy e sicurezza
Postazioni fisse autorizzate, log senza dati personali e foto prive di persone, autenticazione dei verbali, scadenza e revisore. Non usare per previsioni, decisioni sulla viabilità, rischio alluvione, frana o protezione civile operativa.

## Distinzione e fonte
UC-302 tratta reset, overflow e impulsi mancanti nel logger; UC-031/166 calibrazione; UC-113 manutenzione generica; UC-359 contaminazione di un campione; UC-311 osservazioni dei ristagni. Qui il **percorso fisico dell'acqua a monte di un contatore funzionante** può invalidare l'interpretazione dello zero e richiede una revisione retrospettiva delimitata. Riferimento: [Tipping Bucket Rain Gauges in Hydrological Research, Sensors 2023, sez. 3.3.3 e 4.2.3](https://doi.org/10.3390/s23125385), che documenta ostruzioni, pulizia e controlli di calibrazione. Nessuna prestazione del sensore scolastico è dedotta dalla fonte.
