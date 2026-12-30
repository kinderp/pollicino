# UC-447 — Raiatea: verifica della navigazione da tastiera delle lezioni offline

**Stato (30 dicembre 2026):** proposta documentale, non implementata né collaudata. Difficoltà media software, medio-alta per review accessibilità. PHY LoRa congelato, MAC, firmware e driver invariati. [Indice](INDEX-2026-12-30.md) · [Catalogo](CATALOG.md).

## Problema e valore
Un'esercitazione HTML completa e con tutti gli hash corretti può funzionare con il mouse ma bloccare chi usa solo la tastiera. Ad esempio un quiz apre una finestra di feedback: Tab rimane nel dialogo e né Esc né un pulsante raggiungibile permettono di uscire. Una versione vecchia del pacchetto può avere già una correzione in un'altra cache. Vogliamo recuperare le dipendenze o release autorizzate e verificare un percorso didattico, non dedurre l'accessibilità dal solo download.

## Attori e scenario Messina
Docenti autori di HTML/CSS/JS, Raiatea, revisore accessibilità, cache dei laboratori di Milazzo, Venetico e Rometta, 4–5 relay studenti volontari. Due browser su PC isolati, materiali creati dal docente o pubblici autorizzati. Niente profili BES, identificativi o valutazioni reali degli studenti. I relay portano richieste e esiti fra incontri disgiunti, non si assume collegamento intercomunale diretto.

## Perché PollicinoNet e bearer
LoRa può portare una coordinata di release, ID del task e breve stato di verifica nei limiti esistenti; BLE manifest e report compatti; Wi-Fi/LAN o Internet opzionale asset completi e patch; SSD/USB o trasporto fisico per pacchetti. DISCOVERY trova release correttiva, EXACT verifica manifest e hash della release completa; SEMANTIC spiega un difetto ma non certifica l'accessibilità. Nessun aggiornamento parziale: applicare il gate di release coerente UC-435.

## Gate candidato
Per una release immutabile dichiarare profilo browser/versione, viewport, task didattico, azioni da tastiera, esiti attesi, autorizzazioni e hash delle risorse. Testare con rete esterna disabilitata e profilo pulito. Registrare focus e azioni rilevanti nel solo ambiente di test, mai keylogging di utenti. Esempio: ingresso quiz -> Tab alla risposta -> Space selezione -> Tab/Enter invio -> dialogo feedback -> Esc o pulsante tastiera -> ritorno al controllo previsto -> prossima domanda. Verificare che il focus sia visibile, ordine significativo, assenza di trappole, funzionamento dei controlli, ritorno sensato dal dialogo. Stati MISSING_ASSET, TASK_FAIL, TASK_UNKNOWN, TASK_PASS, REVIEWED_FOR_PROFILE; passare il test non significa conformità generale WCAG né idoneità a tutti gli ausili. La review umana resta necessaria e vale solo per versione/profilo/task dichiarati. Un esito successivo per una release diversa non promuove automaticamente la precedente.

## Software e criteri proposti
12 mini pacchetti HTML autorizzati, varianti con focus intrappolato, ordine confuso, handler solo mouse, focus invisibile, dialogo valido, asset mancanti e revisioni tardive. Automatizzare percorsi prescritti con Playwright e verifica manuale; registrare manifest e hash; nessun task bloccato o non verificato dichiarato PASS. Confrontare gate hash-only con gate funzionale. Non eseguito.

## Hardware, privacy e sicurezza
Due PC e tastiere, opzionale screen reader con revisore esperto; 4–5 board per diffusione dei ticket e ricezione delle release, misurare byte, ritardi e completamento del task nell'ambiente previsto. Non chiedere agli studenti di rivelare condizioni personali; eventuale partecipazione umana volontaria e autorizzata, senza registrazioni di tasti personali. Sandbox, rete esterna bloccata, asset autorizzati, manifest e review autenticati; nessun codice non fidato eseguito in produzione.

## Distinzione
UC-192 accessibilità del derivato, UC-229 eseguibilità del pack, UC-423 rendering tipografico, UC-435 attivazione coerente, UC-342 notazione matematica assistiva. Qui la verifica riguarda l'interazione sequenziale e la possibilità di completare ed uscire da un task via tastiera. Riferimenti W3C: https://www.w3.org/WAI/WCAG21/Understanding/no-keyboard-trap e https://www.w3.org/WAI/WCAG22/Understanding/focus-order.html .
