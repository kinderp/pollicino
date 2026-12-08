# UC-381 — Dataset AI distribuiti: separazione per oggetto fisico prima del training

**Stato:** proposta documentale, 8 dicembre 2026. Nessun benchmark eseguito. Difficoltà medio-alta.

## Problema e scenario
Tre laboratori fotografano clip stampate in 3D per addestrare un classificatore. Cinque foto della stessa clip sono file differenti, anche quando lo sfondo o l'angolo cambia molto. Se alcune entrano nel training e altre nel test, il modello può sfruttare caratteristiche della stessa clip già vista. Non basta confrontare gli hash delle immagini. Per valutare la capacità di generalizzare a nuove clip, tutte le osservazioni della stessa istanza fisica (e le loro derivazioni) devono appartenere allo stesso split. Il gruppo dipende dall'obiettivo: per generalizzare a nuovi progetti si raggruppa per progetto, non soltanto per istanza. Non è una promessa di assenza di ogni leakage.

Attori: laboratori maker, curatore dataset, valutatore, DNA/DNATrace per ID sintetici degli oggetti e relazioni di derivazione, Raiatea per manifest e protocollo, cache e relay degli studenti. Una clip dimostrativa può essere fotografata a Milazzo e Venetico; un relay trasporta un piccolo manifest al curatore di Rometta, senza registrare i tragitti. Nessuna copertura intercomunale presunta.

## Perché PollicinoNet e bearer
La relazione gruppo/campione è piccola rispetto alle immagini. LoRa porta ID di round, revisione e conflitti compatti; BLE per manifest piccoli; Wi-Fi/Internet/SSD/trasporto fisico per manifest estesi e immagini autorizzate. DISCOVERY indica una revisione disponibile; EXACT identifica protocollo, split e campioni con hash completi; SEMANTIC descrive classi e famiglia senza provare identità. Il PHY congelato rimane invariato.

## Regola proposta
Round = obiettivo, definizione di gruppo, universo atteso, versione tassonomia, regola di assegnazione e seed, revisione manifest. Sample = sample_id, blob_hash, group_id, parent_sample_ids, origine autorizzata, split, revisione. Identità del gruppo assegnata dal curatore, non dedotta dalla sola somiglianza; derivazioni ereditano l'origine. Un gruppo non può occupare più split nello stesso round. Manifest mancanti o conflitti di identità = QUARANTINE; riconciliare prima di congelare lo split. Una fusione tardiva di gruppi già distribuiti invalida la certificazione di separazione del round interessato, non autorizza il riuso del holdout per tuning. Se necessario, nuovo round con holdout realmente fresco. Tenere distinto l'audit dei gruppi da UC-114 audit di contenuti simili e UC-210 generalizzazione fra sedi.

## Software immediato
Fixture: 20 oggetti sintetici, 5 immagini/derivati ciascuno, 3 laboratori; gruppi condivisi fra sedi, conflitto di ID, manifest mancanti, duplicati e fusioni tardive. Confrontare split casuale per file con split per gruppo (ad esempio GroupKFold per cross-validation). Accettazione: zero gruppi certi condivisi fra training e valutazione nel round approvato; gruppi incerti esclusi o round incompleto; nessuna revisione tardiva riabilitata tacitamente; risultati riproducibili dato il manifest congelato. Eventuali metriche modello solo in esperimento separato preregistrato; nessun guadagno o perdita presunti.

## Hardware, privacy e sicurezza
4–5 schede e 3 PC con fotocamere opzionali, clip/figure inerti con etichette; nessuna immagine di persone o dati scolastici personali. ID di gruppo opachi e circoscritti al round, accesso autorizzato al manifest, firme/controllo del curatore e nessuna diffusione dei dati di holdout prima della chiusura. Misurare trasferimento dei manifest e riconciliazione attraverso contatti disgiunti, senza confondere integrità di trasporto con validità del benchmark.

## Originalità e fonte
UC-110 seleziona rappresentanti simili; UC-114 cerca overlap; UC-182 protegge le risposte holdout; UC-210 confronta siti; UC-363 aggrega metriche su shard. Qui si assegna preventivamente l'intera famiglia di osservazioni correlate a uno split, anche se i byte e i siti differiscono. [scikit-learn GroupKFold](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.GroupKFold.html). [Catalogo](CATALOG.md).
