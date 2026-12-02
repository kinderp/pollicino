# UC-362 — IoT scolastico: ritardo di risposta delle sonde di temperatura

**Stato:** proposta documentale, 2 dicembre 2026. Nessuna misura. Difficoltà media.

## Problema e scenario
Due sonde possono essere calibrate correttamente a regime ma rispondere a velocità diverse quando cambia la temperatura. Una soglia attraversata tardi potrebbe essere confusa con un fenomeno ambientale tardivo oppure con una consegna tardiva. Docenti, logger, due sonde idonee al mezzo, riferimento indipendente, collector e relay scolastici. Laboratori di Milazzo e Venetico scambiano evidenze attraverso checkpoint autorizzati, ad esempio Rometta; nessun percorso personale registrato.

## PollicinoNet e bearer
Il logger registra localmente il tempo di osservazione, il riferimento e la sequenza, distinti dal momento della consegna. LoRa porta ID prova, qualità e intervalli di risposta; BLE diagnostica; Wi-Fi/Internet/USB o trasporto fisico per serie complete, profili e strumenti. DISCOVERY: profilo/prova disponibile; EXACT: serie, riferimento e metodo; SEMANTIC: transitorio, stabile, inconcludente. La rete non rende la sonda più veloce.

## Contratto
Trial={run_id,probe_id,deployment,medium,mounting,reference_id,method_hash,step_interval,initial_plateau,final_plateau,sample_period,clock_quality}. Sample={event_id,run_id,observed_at,raw,unit,quality}. Review={trial_id,t50_interval?,t90_interval?,model_assumptions,evidence_hash,revision,state}. Soglie relative all'escursione documentata, con direzione corretta in riscaldamento e raffreddamento; t90 è tempo al 90% della variazione, non al 90% della temperatura assoluta. Per risposta monotona di primo ordine tau è tempo al 63,2%; non forzare quel modello. Intervallo di attraversamento delimitato da campioni validi e riferimento temporale; se oscillazioni, plateau non identificato o riferimento inadeguato, INCONCLUSIVE. Distinguere ritardo fisico della sonda, campionamento e ricezione; non retrodatare automaticamente il campione. Conservare raw e revisioni, niente correzioni automatiche di allerta.

## Software subito (proposto)
12 prove sintetiche con due costanti note, salite/discese, risposta non esponenziale, rumore, lacune, timestamp incerti, duplicati e arrivi fuori ordine. Confrontare soglia su tempo di ricezione e stima su tempo di osservazione con evidenza di riferimento. PASS: nessuna soglia dichiarata certa senza campioni sufficienti; il caso monotono ben campionato contiene l'attraversamento dell'oracolo nell'intervallo stimato; arrivi tardivi revisionano la stima senza riscrivere il raw.

## Hardware e limiti
3–4 schede, 2 PC, due sonde idonee, riferimento più rapido e verificato, due contenitori con acqua fresca e tiepida in condizioni innocue e sorvegliate; alimentazione a bassissima tensione separata dall'acqua. Ripetere salita/discesa e mantenere mezzo, immersione, geometria e agitazione comparabili; registrare incertezza e scarto dal modello. Nessuna misura di ambiente reale o prestazione dichiarata.

## Privacy, sicurezza e distinzione
Nessun dato sanitario, domestico o di posizione personale. Autenticazione delle prove e metadati; controlli sul range. UC-031/166 trattano calibrazione a confronto; UC-330 posizione della sonda; UC-353 saturazione e cambio di scala; UC-356 associazione sensore/postazione; UC-359 contaminazione fra campioni. UC-362 misura la dinamica temporale dell'intera installazione a parità di contesto. Riferimento tecnico (esempio per aria, non protocollo per acqua): https://www.baranidesign.com/faq-articles/2022/7/25/how-to-test-an-air-temperature-sensor-response-time .
