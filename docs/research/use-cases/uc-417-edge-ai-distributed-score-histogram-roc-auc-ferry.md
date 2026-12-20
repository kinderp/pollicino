# UC-417 — Edge AI: ROC-AUC globale da conteggi di punteggi distribuiti

**Stato (20 dicembre 2026):** proposta documentale, non implementata né valutata. Difficoltà media–medio-alta. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema concreto
Due scuole valutano un classificatore binario di componenti didattici con dati artificiali. ROC-AUC misura quanto bene il punteggio del modello ordina i positivi rispetto ai negativi (una coppia a pari merito vale mezzo punto). Mediare AUC locali non ricostruisce le coppie tra scuole. Esempio: A ha positivo 0,9 e negativo 0,8; B ha positivo 0,2 e negativo 0,1. Entrambi hanno AUC 1, ma globalmente tre delle quattro coppie positivo-negativo sono ordinate correttamente: AUC 0,75. Anche una sede con una sola classe contribuisce a una AUC globale quando l'altra classe arriva da altrove.

## Attori e scenario Messina
Docente coordinatore, laboratori di Milazzo, Venetico e Rometta, worker PC/Raspberry Pi, Raiatea per protocollo di valutazione, Romeo per immagini di oggetti inerti, revisore e relay degli studenti. Il modello produce punteggi localmente e la rete trasporta conteggi piccoli per punteggio, non necessariamente ogni immagine. Lo store-and-forward permette di completare il risultato quando arrivano shard e revisioni. LoRa per riferimenti e piccoli contatori se rientrano nel budget; BLE per riepiloghi; Wi-Fi/Internet/SSD/trasporto fisico per modello, manifest grandi e punteggi autorizzati. Non si presume copertura radio fra comuni. DISCOVERY è un riferimento; EXACT trasporta il riepilogo identificato e verificato; SEMANTIC non dimostra metriche.

## Modello matematico candidato
Round(round_id, model_hash, preprocessing_hash, score_profile_hash, positive_class, dataset_manifest, expected_disjoint_shards, tie_policy).
Shard(shard_id, revision, profile_hash, expected_count, valid_count, unknown_count, positive_counts_by_score, negative_counts_by_score, proof_of_partition, evidence_hash).
Fissare prima del test un profilo di punteggi interi ordinati (ad es. 0..15), con conversione monotona dichiarata e stessa classe positiva; non mediare punteggi calibrati su scale diverse. Per ogni livello s, P_s e N_s sono conteggi di positivi e negativi. Dopo aver sommato solo shard disgiunti, con P e N totali non nulli, calcolare:

    twice_wins = sum_s P_s * (2 * sum_{t<s} N_t + N_s)
    AUC = twice_wins / (2 * P * N)

Contatori interi a capacità verificata o big integers; risultato razionale esatto rispetto ai punteggi discreti, non rispetto ai punteggi originali eventualmente quantizzati. Se fasce rappresentano intervalli di score continui e l'ordine interno è ignoto, un limite inferiore conta solo vittorie fra fasce diverse, uno superiore aggiunge tutte le coppie miste nella stessa fascia; non dichiarare pari merito reale. Zero P o N globale = UNDEFINED. Nessuno shard mancante vale zero; marcare risultato parziale e denominatori, sospendere dichiarazione di benchmark completo. Revisioni sostituiscono esplicitamente la stessa partizione, duplicati non risommati; sovrapposizioni non risolvibili restano in quarantena.

## Prova software
24 fixture artificiali: due/tre shard, ordini incrociati, pari merito, shard monoclasse, assenza di una classe globale, score incompatibili, duplicati, sovrapposizioni, revisioni e lacune. Oracolo enumerazione di tutte le coppie sui punteggi ammessi e confronto facoltativo con scikit-learn su input discreti. PASS: identico rapporto razionale sui casi completi e validi, AUC originale contenuta nei limiti per intervalli ordinati, nessuna AUC completa con shard mancanti o incompatibili. Confrontare trasmissione di score etichettati con contatori densi/sparsi e overhead reale della codifica; non presumere un vantaggio per piccoli dataset. Registrare byte, CPU, ampiezza limiti e stato di completezza.

## Hardware
4–5 schede e 2–3 PC/Raspberry Pi; camera opzionale per componenti inerti, nessuna persona ripresa. Eseguire prima su fixture identiche, poi su dataset pubblico o autorizzato congelato con etichette riviste. LoRa con adapter invariato per soli riepiloghi ammissibili. Misurare byte, tempi, ricezione applicativa e riproducibilità fra worker; non dichiarare accuratezza, prestazioni radio o comparabilità fuori dal profilo prima dei test.

## Privacy e sicurezza
Solo dati sintetici o pubblici autorizzati; niente voti, dati biometrici o sanitari. Conteggi piccoli possono rivelare informazioni: limitare gruppi/visibilità, non pubblicare shard identificabili, autenticare manifest e revisioni, conservazione limitata. Non assumere anonimato dai soli aggregati. Nessun uso decisionale ad alto rischio; la metrica non è prova di calibrazione o sicurezza.

## Novità
UC-038 organizza round AI, UC-140 lega etichette ritardate e calibrazione, UC-363 ricompone matrici di confusione a policy fissata, UC-399 tratta top-k e pareggi, UC-407 istogrammi e quantili di una serie. Qui si ricostruisce un **indicatore di ordinamento fra coppie di classi anche fra siti**, con due istogrammi e pareggi espliciti. La quantizzazione modifica il contratto della metrica; EXACT dei riepiloghi non significa ricostruzione dell'intero dataset.

Riferimento: [scikit-learn roc_auc_score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.roc_auc_score.html) per il calcolo di riferimento dai punteggi e dalle etichette.

[Catalogo](CATALOG.md) · [Indice 20 dicembre](INDEX-2026-12-20.md).
