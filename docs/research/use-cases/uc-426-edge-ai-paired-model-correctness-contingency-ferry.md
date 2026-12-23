# UC-426 — Edge AI: confronto appaiato di due modelli con tabella degli esiti

**Stato (23 dicembre 2026):** proposta documentale, non implementata o collaudata. Difficoltà media/medio-alta. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema concreto
Due versioni di un classificatore di forme geometriche ottengono entrambe accuracy 90% su 100 esempi. Potrebbero sbagliare gli stessi dieci esempi (90 entrambi corretti, 10 entrambi errati), oppure commettere errori completamente disgiunti (80 entrambi corretti, 10 solo A corretto, 10 solo B corretto). Le percentuali marginali non distinguono i casi. Nel secondo caso una modifica di modello cambia 20 esiti individuali, nel primo nessuno. Dati fittizi, non benchmark reale.

## Attori, PollicinoNet e bearer
Docente coordinatore, laboratori di Milazzo/Venetico/Rometta, PC e Romeo/Pi opzionali, revisore, cache Raiatea e 4–5 relay volontari. Ogni laboratorio esegue entrambi i modelli sugli stessi esempi locali e usa le stesse etichette di riferimento. Trasmette una tabella con quattro conteggi, non ogni immagine. DISCOVERY per disponibilità dello shard, EXACT per manifest e conteggi canonici, SEMANTIC per descrizione del test. LoRa per stato e piccoli conteggi se il profilo lo consente; BLE per riepiloghi; Wi-Fi/Internet/SSD/trasporto fisico per dataset, modelli e prove autorizzate. Nessuna copertura radio presunta.

## Regola candidata
Congelare modelli A/B, preprocessing, dataset, etichette, criterio di correttezza, insieme di ID attesi per shard disgiunti e policy di esclusione. Una coppia valida ha esiti verificabili di A e B sullo stesso sample_id e riferimento. Contare n11 (entrambi corretti), n10 (solo A), n01 (solo B), n00 (entrambi errati), missing (coppia non valida o assente). Aggregare per somma su shard disgiunti ammessi; repliche di trasporto non contano come nuovi esempi. Rifiutare manifest incompatibili, conflitti, sovrapposizioni non risolte. Se manca uno shard, dichiarare copertura incompleta; niente zero implicito. Delta accuracy B-A sulle coppie ammesse = (n01-n10)/n, dove n è somma delle quattro celle. Disaccordo di correttezza = (n01+n10)/n (non coincide necessariamente con disaccordo fra etichette predette, perché due predizioni sbagliate possono essere diverse). Per n=0 non calcolare percentuali. Test esatto di McNemar opzionale sui conteggi discordanti, sotto ipotesi di coppie indipendenti e protocollo prefissato; con zero discordanti p=1 nel modello binomiale esatto. Non trattare sequenze correlate dello stesso oggetto come indipendenti. Nessuna conclusione di superiorità o equivalenza senza disegno appropriato.

## Software subito (proposto)
24 fixture con quattro celle, parità, nessuna coppia, etichette revisionate, predizioni mancanti, shard duplicati, sovrapposizioni e conflitti. Confrontare con join centralizzato per sample_id e calcolo indipendente di conteggi e delta; opzionalmente statsmodels per McNemar. PASS: tabella e delta identici all'oracolo sulle coppie valide, nessun falso round completo, nessuna conclusione sugli esempi mancanti. Stimare payload numerico: quattro contatori uint32 = 16 byte per shard, esclusi missing, manifest, firma, overhead e ritrasmissioni; non un benchmark LoRa.

## Hardware
4–5 schede, due PC o Raspberry Pi, modelli piccoli e forme geometriche artificiali; nessuna telecamera necessaria. Distribuire manifest/dataset via bearer ricco, poi spedire conteggi e misurare consegne, byte e ritardi. Verificare che gli output effettivi corrispondano alle revisioni dichiarate. I risultati AI e radio rimangono separati.

## Privacy e sicurezza
Dataset sintetici/pubblici autorizzati, niente immagini di persone o voti scolastici, aggregati piccoli solo nel contesto autorizzato (non anonimato garantito), autenticazione e controllo dell'integrità; niente rilascio del holdout prima dell'impegno previsto. Non classificare persone.

## Anti-duplicati e contesto
UC-101 sceglie campioni discordanti per revisione; UC-363 ricompone matrici di un singolo classificatore; UC-182 protegge il holdout; UC-418 confronta risultati di consegna stratificati; UC-413 misura accordo fra sensori. Qui il nuovo obiettivo è ricomporre congiuntamente la correttezza appaiata dei due modelli rispetto allo stesso riferimento, anche quando le percentuali marginali sono uguali. Riferimento: https://www.statsmodels.org/stable/generated/statsmodels.stats.contingency_tables.mcnemar.html . Nessuna garanzia applicativa approvata.
