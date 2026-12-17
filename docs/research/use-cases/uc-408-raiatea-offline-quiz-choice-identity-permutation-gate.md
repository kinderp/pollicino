# UC-408 — Raiatea: quiz offline con risposte legate all'identità delle opzioni

**Stato (17 dicembre 2026):** proposta documentale, non implementata né testata. Difficoltà media. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema concreto
Una stessa domanda di informatica viene distribuita a due classi offline. Le risposte sono mescolate per esercitarsi: l'opzione corretta «stack» appare come A su un PC e C su un altro. Se i risultati trasportano soltanto la lettera, il docente può attribuire un esito sbagliato anche quando il file arriva integro. Anche una correzione tardiva della domanda può cambiare la chiave. Serve separare identità stabile dell'opzione, posizione visualizzata e revisione della domanda.

## Attori e scenario Messina
Docenti, Raiatea, due cache scolastiche ipotetiche a Milazzo e Venetico, terzo checkpoint a Rometta, 4–5 relay volontari e partecipanti sintetici. Usare quiz pubblici di autovalutazione su DNS, Linux o C, non verifiche reali con voti. Studenti trasportano manifest e esiti artificiali durante incontri successivi; nessuna traiettoria o copertura intercomunale presunta.

## Perché PollicinoNet e bearer
DISCOVERY annuncia il quiz e la revisione; EXACT conserva manifest, mappa di presentazione, risposta e chiave autorizzata; SEMANTIC può mostrare un riepilogo non autoritativo. LoRa per ID, digest, stati e piccole risposte dimostrative entro limiti; BLE per cache vicine; Wi-Fi/Internet/USB/trasporto fisico per quiz, immagini e pacchetti di evidenze. Le risposte corrette non sono pubblicate sui relay in un eventuale profilo riservato. Nessuna necessità di Internet durante la prova.

## Contratto proposto
Item(item_id, revision_hash, option_ids, texts, scoring_profile_hash, shuffle_allowed); Delivery(attempt_id, item_revision_hash, presentation_permutation, renderer_profile, manifest_hash); Response(attempt_id, item_revision_hash, delivery_hash, selected_option_ids, revision); Evaluation(response_hash, scoring_profile_hash, evaluator_authority, verdict).
I caratteri A/B/C sono etichette di vista: l'identità viene salvata al momento della selezione, legata alla permutazione realmente mostrata. Validare che la mappa sia una biiezione (tutte e sole le opzioni, una volta) e rispetti eventuali posizioni fisse e vincoli. Non mescolare quesiti con riferimenti posizionali o dipendenze semantiche non validate. In assenza di manifest, chiave o revisione esatta esito PENDING; incongruenza QUARANTINE; risultato nuovo dopo rettifica esplicitamente revisionato senza cancellare l'esito storico. Il docente valida le domande e mantiene responsabilità didattica.

## Esperimento software immediato
24 permutazioni di quattro opzioni, 3 cache, domande con due revisioni, ricevute duplicate, riavvii, opzioni fisse, manifest mancanti e alterati. Confrontare sistema ingenuo basato su lettera e mapping per ID. Accettazione: stesso esito per la stessa scelta logica su tutte le permutazioni valide; nessun esito approvato su revisione errata, mappa invalida o chiave assente. Testare anche domande non mescolabili e risposta multipla; contare byte e casi in attesa. Nessuna valutazione automatica reale.

## Hardware, privacy e sicurezza
4–5 schede, due PC o Raspberry Pi, cache locali e quiz inventati. Distribuire due versioni di presentazione, scollegare Internet e consegnare esiti attraverso relay su finestre diverse. Verificare ricevute e corrispondenza al manifest visualizzato. Autenticare manifest e chiavi, separare autorità autore/valutatore, non diffondere dati studenti, nomi, voti o risposte reali. Il prototipo non dimostra sicurezza di esami, equità psicometrica o riservatezza della chiave su client non fidati.

## Anti-duplicati e fonte
[UC-054](uc-054-offline-assignment-submission-feedback-courier.md) conserva consegne e feedback; [UC-165](uc-165-prepositioned-sealed-release-package-courier.md) distribuisce pacchetti a rilascio differito; [UC-243](uc-243-offline-robotics-challenge-evidence-adjudication.md) riconcilia punteggi e prove. Qui la correttezza dipende dall'identità dell'opzione nella specifica presentazione, non dalla sola consegna. Riferimento: [1EdTech QTI 3 Beginner's Guide, Choice Interaction](https://www.imsglobal.org/spec/qti/v3p0/guide), consultato il 17 dicembre 2026; identificatori delle scelte e response processing. Nessuna pretesa di implementare l'intero standard.
