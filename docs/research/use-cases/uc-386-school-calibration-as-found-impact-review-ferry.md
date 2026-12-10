# UC-386 — IoT/DNA: revisione delle misure dopo una verifica strumentale fuori tolleranza

**Stato:** proposta documentale, 10 dicembre 2026. Nessuna misura o test. Difficoltà media software, medio-alta per la verifica strumentale. PHY LoRa congelato, MAC, driver e firmware invariati.

## Problema e scenario

Un termometro scolastico confrontato con un riferimento risulta fuori dalla tolleranza didattica adottata. Era stato usato da due laboratori in giorni diversi. Dopo una nuova regolazione funziona correttamente, ma ciò non stabilisce quando sia iniziato lo scostamento né dimostra che tutte le misure precedenti siano errate. Un esempio fittizio: controllo iniziale OK al giorno 1, nuovo controllo fuori tolleranza al giorno 10, regolazione e controllo OK al giorno 11. Le osservazioni fra i primi due controlli richiedono valutazione di impatto, non correzione automatica.

Attori: laboratori di Milazzo e Venetico, docente custode dello strumento, riferimento indipendente, collector e revisore, DNA per prestito e storia di utilizzo, Raiatea per elaborati derivati, relay volontari a Rometta. Nessuna collaborazione reale presunta.

## Perché PollicinoNet e bearer

L'esito della verifica è piccolo, ma può cambiare l'interpretazione di molti dati già distribuiti. Store-and-forward porta prima la segnalazione e poi il rapporto completo; gli utilizzatori interrogano i propri manifest per trovare le osservazioni e gli elaborati interessati. LoRa: ID strumento/epoca, codice verifica, avviso e digest entro formato esistente; BLE per rapporti compatti, Wi-Fi/Internet/USB per log, certificati dimostrativi e ricalcoli; trasporto fisico per strumento e riferimento. DISCOVERY è un avviso, EXACT lega l'evidenza esatta e le revisioni; SEMANTIC non è certificazione.

## Schema applicativo proposto

Check={check_id,instrument_id,configuration_hash,range,reference_id,observed_at,clock_quality,as_found_result,as_left_result,uncertainty,authority,report_hash}. Usage={observation_id,instrument_id,configuration_hash,range,observed_at,check_ref,derived_refs}. Review={check_id,scope,possibly_affected_ids,status,reason,evidence_refs,revision}.

- Delimitare il periodo potenzialmente interessato usando ultima verifica pertinente documentata, epoche, campo di misura e incertezza temporale. Se il limite iniziale non è noto, dichiararlo; un check positivo non certifica ogni istante intermedio.
- Conservare dato grezzo, as-found (prima della regolazione) e as-left (dopo), senza sovrascrivere. Stati: PENDING_REVIEW, POSSIBLY_AFFECTED, UNAFFECTED_WITH_EVIDENCE, REVISED_WITH_EVIDENCE, UNKNOWN. Un esito nuovo fuori tolleranza può riaprire una revisione.
- Nessuna sottrazione sistematica dello scostamento misurato oggi da tutte le letture storiche; non inferire deriva lineare. Un docente approva la revisione motivata, riferita a configurazione, intervallo e campo.
- Gli elaborati derivati puntano alle osservazioni esatte e alle revisioni; l'avviso non raggiunge necessariamente tutti subito. Una cache offline dichiara la freschezza della revisione nota, non assenza di problemi.

## Software subito

3 laboratori virtuali, 36 osservazioni sintetiche, 4 controlli, due campi di misura, un cambio di configurazione, 6 duplicati e arrivi fuori ordine. Simulare una scoperta as-found fuori tolleranza e successivo as-left OK. Oracolo per casi artificiali determinati e classe UNKNOWN per storia indeterminata. Pass: nessuna misura potenzialmente coinvolta automaticamente approvata perché lo strumento è stato regolato; nessun valore grezzo modificato; nessuna correzione retrospettiva non giustificata; propagazione idempotente degli avvisi ai derivati. Misurare ritardo fino a revisione locale e numero di richieste duplicate.

## Hardware e sicurezza

3–4 schede, 2 PC, due termometri a bassissima tensione o termometri autonomi e un riferimento adeguato alla procedura didattica. Usare temperature ordinarie e confronto supervisionato; non manomettere strumenti certificati: simulare l'errore tramite offset nel logger di prova chiaramente marcato. Verificare che i relay trasportino avvisi e revisioni in incontri disgiunti, senza misurare percorsi personali. Identità e rapporti autenticati, accesso limitato, nessun dato sanitario, nessun uso industriale o certificazione metrologica. Non pubblicare seriali reali, voti o identità dei custodi.

## Distinzione e riferimento

UC-031 conserva calibrazioni, UC-166 confronto in co-locazione, UC-113 manutenzione, UC-315 idoneità preventiva al prestito, UC-356 associazione sensore/postazione, UC-366 retrospettiva specifica del pluviometro ostruito, UC-120 invalidazione generica dei derivati. Qui si isola l'**impatto retrospettivo di una verifica fuori tolleranza, con as-found/as-left, campo e grafo di utilizzo dello strumento**, applicabile a più tipi di sensore. Riferimento tecnico di settore: https://www.simco.com/blogs/instrument-found-out-of-tolerance-how-to-evaluate-and-document-the-impact/ (non requisito di accreditamento per il laboratorio scolastico).
