# UC-359 — IoT scolastico: campioni bianchi e trascinamento fra misure d'acqua

**Stato:** proposta documentale del 1 dicembre 2026, non implementata né misurata. Difficoltà media software, medio-alta per la qualità fisica. PHY LoRa congelato invariato.

## Problema e attori
Un gruppo misura la conducibilità di due bicchieri dimostrativi. Dopo una soluzione più salina, la sonda o il contenitore può trattenere residui e alterare la misura successiva. Un controllo con acqua di riferimento a bassa conducibilità, usato secondo protocollo, può suggerire che il sistema non sia stato pulito adeguatamente. Non basta correggere numericamente a posteriori, e un controllo mancante non equivale a un controllo passato.
Docenti di Scienze/Informatica, due laboratori, sensore EC e temperatura, campione di controllo didattico, logger, collector, revisore e relay volontari.

## Scenario Messina e perché PollicinoNet
A Milazzo e Venetico si preparano soltanto acqua e soluzioni innocue di sale da cucina con procedure supervisionate, nessun campionamento di acqua potabile o costa. Una sessione genera letture e controllo prima/dopo; il record di controllo può arrivare dopo le letture attraverso relay che visitano checkpoint autorizzati a Rometta e Milazzo in giorni diversi. Il collector conserva i raw e rivaluta lo stato del gruppo, senza cancellare o inventare misure. Nessuna copertura intercomunale presunta.
DISCOVERY: sessione e controllo disponibile; EXACT: sequenza di osservazioni, controllo, protocollo, unità e revisione; SEMANTIC: «controllo superato», «possibile trascinamento», «non valutabile», non certificazione sanitaria.

## Contratto proposto
Run={run_id,station,method_version,sensor_deployment,reference_lot,calibration_ref,temperature_context,expected_control_interval,sequence_plan}; Reading={event_id,run_id,step_index,kind:BEFORE_CONTROL|SAMPLE|AFTER_CONTROL,raw,unit,temp,rinse_event_ref,quality}; Review={run_id,affected_steps,control_ids,rule_version,state,evidence_ref}. Stato PENDING_CONTROL, CONTROL_OK, SUSPECT_CARRYOVER, INCONCLUSIVE. Regole di validità predefinite per il riferimento e la procedura; control pass non prova assenza di ogni contaminazione. Se manca un controllo, è fuori soglia, o la sequenza è incompatibile, non dichiarare i campioni interessati verificati. Non sottrarre semplicemente il valore del bianco; eventuale correzione richiede un metodo validato separatamente.

## Bearer
LoRa: piccoli eventi e stati di controllo nei limiti del payload esistente; BLE: diagnostica/logger; Wi-Fi/LAN/Internet: serie raw e protocollo; USB o trasporto fisico: strumenti o archivi non personali. Nessun bisogno di trasportare campioni reali fra studenti.

## Software subito
12 sessioni sintetiche, 4 campioni per sessione e controlli prima/dopo; iniettare carryover fittizio, controllo sopra soglia, mancante o tardivo, temperatura incompatibile, duplicato, confusione fra run e reinvio dopo reboot. Oracolo indipendente di sequenza e qualità; confrontare aggregazione ingenua e gate. PASS: nessuna sessione con controllo obbligatorio assente o fallito dichiarata verificata; nessun controllo di un'altra sessione applicato; revisione deterministica quando arriva il record mancante; raw invariati. Misurare stati incerti/risolti, errori di associazione, dimensione dei record e tempo simulato.

## Hardware
3–4 schede LoRa, 2 PC, sensore EC a bassa tensione, termometro e strumento/riferimento idoneo. Usare bicchieri separati, acqua e sale, pulizia secondo istruzioni del sensore, separare elettricità e liquidi. Confrontare sequenze supervisionate con risciacquo controllato; registrare valori reali, ripetizioni, limiti e protocollo. Il controllo didattico non è un bianco certificato; nessun risultato ambientale, sanitario o radio anticipato.

## Privacy/sicurezza
Solo ID di sessione e postazione autorizzata, niente dati personali, nessun tracciamento di studenti, autenticità di risultati e revisioni, niente dispositivi su reti idriche reali. Docente responsabile dell'esperimento.

## Distinzione e riferimento
UC-171 confronta sensori e riferimenti tardivi; UC-269 contestualizza EC nel suolo; UC-335 lega infiltrazione al metodo; UC-353 tratta saturazione; UC-356 l'associazione sensore/postazione. Qui il controllo riguarda **la contaminazione introdotta dalla sequenza di misura e dall'attrezzatura**, con evidenza di un controllo negativo che arriva separatamente e condiziona un intero segmento. [USGS, Guidelines for automatic samplers](https://pubs.usgs.gov/publication/tm1D12/full): i field equipment blanks sono usati per valutare contaminazioni introdotte dal processo. Riferimento concettuale, non adozione di un protocollo USGS certificato.
