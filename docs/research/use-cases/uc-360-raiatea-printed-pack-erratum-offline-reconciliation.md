# UC-360 — Raiatea: correggere dispense già stampate e distribuite offline

**Stato:** proposta documentale del 1 dicembre 2026, non implementata né collaudata. Difficoltà media/medio-alta. Nessuna modifica al PHY LoRa congelato, MAC, driver o firmware.

## Problema concreto
Un docente distribuisce una dispensa cartacea di informatica V1 in tre scuole. Dopo aver scoperto un errore in un diagramma DNS, pubblica V2. Aggiornare le copie PDF non aggiorna i fogli già consegnati. Il docente dell'altra sede può ricevere la correzione soltanto dopo un contatto opportunistico. Serve sapere quale revisione fisica la classe sta usando e consegnare un'errata corrige o una pagina sostitutiva, senza registrare i singoli studenti.

## Attori e scenario Messina
Autore/docente, Raiatea, revisore, stampante, responsabile della distribuzione di ciascuna classe o biblioteca, cache e relay volontari. Milazzo stampa materiale originale pubblico; Venetico ha una copia V1, Rometta una copia V2. Un relay trasporta un avviso compatto con riferimento esatto alla revisione interessata; la pagina corretta arriva su altro bearer o viene stampata dalla cache. Nessun contatto radio intercomunale garantito.

## Perché PollicinoNet
Un erratum può essere molto più piccolo del PDF; il sistema permette di farlo viaggiare prima dell'intera revisione. Il collegamento fra oggetto digitale e lotto cartaceo è esplicito. DISCOVERY: revisione/erratum disponibile; EXACT: manifesto firmato, hash della sorgente, pagina/ancora logica e derivato approvato; SEMANTIC: testo della correzione comprensibile, non autorità alternativa. La stampa non può essere ritirata o aggiornata da remoto.

## Contratto
PrintEdition={work_id,edition_id,source_hash,layout_hash,language,format,print_batch_id,scope,printed_count_optional}; Erratum={erratum_id,affected_edition_ids,logical_anchor,page_map,old_claim_ref,replacement_ref,approved_by,epoch,signature}; LocalAction={site_id,batch_id,erratum_id,action_state,verified_count_optional,evidence_ref}. ID pubblico di edizione in chiaro e QR facoltativo con alternativa testuale, nessun QR individuale. Una variante in altra lingua o con carattere grande può avere pagine diverse: ancore logiche e mapping revisionati separatamente. Stati UNKNOWN_VERSION, CORRECTION_KNOWN, REPLACEMENT_AVAILABLE, LOCAL_ACTION_REPORTED, VERIFIED_SAMPLE, SUPERSEDED. Distinguere ricezione, stampa, consegna della correzione e verifica di un campione; una ricevuta del docente non dimostra che tutte le copie siano state corrette. Se edizione ignota o mapping ambiguo, chiedere verifica umana e non applicare una patch alla cieca. Revisioni tardive non annullano una correzione più recente.

## Bearer
LoRa: ID revisione e avviso firmato compatto, richiesta della pagina/erratum; BLE: piccolo testo e manifest; Wi-Fi/Internet: PDF/HTML/audio accessibili approvati; USB/trasporto fisico: file o fogli di correzione. Non serve Internet continuo; non promettere consegna istantanea.

## Software
Tre edizioni fittizie (italiana, PT-BR e grande stampa), 4 lotti, 2 errata corrige, 3 cache, 18 eventi di consegna/stampa/riscontro simulati. Iniettare mapping pagine diverso, revisione sconosciuta, avviso tardivo e duplicato, falso firmatario, stampante indisponibile, assenza di un lotto e ricevuta non riferita all'erratum. PASS: nessuna correzione applicata automaticamente a edizione non compatibile; nessuna copia dichiarata corretta solo perché aggiornato il PDF; stati monotoni rispetto a revisione autorevole, duplicati idempotenti, conteggi sconosciuti espliciti. Metriche: byte, lotti raggiunti, lotti verificati e tempo simulato; nessuna metrica di apprendimento.

## Hardware e privacy
3–4 schede LoRa, due PC, stampante e 12 copie fittizie di una dispensa pubblica scritta dal docente. Distribuire a tavoli/lotti, senza nominativi; effettuare una revisione reale di pagina e controllo indipendente su campioni. Nessun registro, PEI/PDP, voto o dato su disabilità/lingua dello studente. Le varianti sono materiali pubblici di test, non profili personali. Firma di pubblicazione, autorizzazioni, niente QR individuale, nessuna cancellazione remota presunta. Non impiegare avvisi di sicurezza reali.

## Distinzione e riferimento
UC-120 invalida derivati digitali; UC-149 rivaluta risposte da fonti corrette; UC-192 gestisce derivati accessibili; UC-320 tratta ritiro assistito cartaceo; UC-342/348 riguardano formule e sottotitoli. Qui la copia **è già fisicamente uscita dalla cache digitale**, quindi serve riconciliare lotto/edizione cartacea e azione correttiva senza tracciare il destinatario. [Crossref Crossmark](https://www.crossref.org/crossmark/) rende visibili correzioni e revisioni anche a chi ha scaricato un PDF in precedenza; il meccanismo cartaceo/offline qui proposto non implica compatibilità o adesione a Crossmark.
