# UC-363 — Edge AI: metriche globali da matrici di confusione distribuite

**Stato:** proposta documentale, 2 dicembre 2026. Nessun benchmark eseguito. Difficoltà medio-alta.

## Problema e attori
Tre scuole valutano lo stesso classificatore di forme geometriche su insiemi disgiunti di dimensioni diverse. Mediare percentuali locali o F1 può dare un risultato diverso dalla metrica calcolata sui campioni complessivi. Una scuola non raggiunta non equivale a zero errori. Docente coordinatore, laboratori, modello congelato, revisore, cache e relay degli studenti.

Esempio puramente aritmetico: A classifica bene 9/10, B 50/100. Media non pesata delle accuracy 70%; accuracy dei 110 campioni 59/110 = 53,64%. Entrambe rispondono a domande diverse; non sono risultati del modello.

## Perché PollicinoNet, Messina e bearer
Milazzo, Rometta e Venetico possono valutare localmente; i relay volontari trasportano piccoli contatori tra checkpoint senza accesso alle immagini o itinerari. LoRa per ID, stato e contatori piccoli se il payload lo consente; BLE per riepiloghi; Wi-Fi/Internet/SSD/trasporto fisico per matrici grandi, manifest, modello e campioni autorizzati. DISCOVERY segnala shard disponibile; EXACT lega profilo e matrice; SEMANTIC descrive popolazione/metrica. Nessuna copertura intercomunale assunta.

## Contratto
Round={round_id,model_hash,runtime_profile,taxonomy_hash,class_order,expected_disjoint_shards,eval_policy,abstention_policy,zero_division_policy}. ShardResult={shard_id,revision,manifest_hash,round_id,counts_matrix,expected_n,scored_n,abstained_n,unlabeled_n,failed_n,result_hash,signature}. Righe verità, colonne predizione incluse astensioni secondo policy esplicita. Per ogni shard garantire coerenza di denominatori e versione; contare una sola volta ogni shard e sostituire revisioni autorizzate senza sommarle; overlap o conflitto quarantinati. Non presumere disgiunzione da hash diversi: assegnare ID di esempio e shard nel manifest autorevole, o dichiarare non verificata la disgiunzione. Sommare matrici solo su partizioni compatibili; derivare accuracy, precision, recall e F1 dopo somma. Pubblicare coverage e policy su astensioni, classe assente e divisione per zero. Tenere separata media tra siti per equità, definendola; se arrivano solo alcuni shard etichettare il risultato PARTIAL. Una firma non prova la correttezza delle predizioni.

## Software immediato (proposto)
Tre shard sintetici di 10, 30, 100 esempi, 3 classi; iniettare classe assente, astensione, label mancante, overlapping IDs, duplicato, revisione, ordine classi scambiato, mismatch modello, shard tardivo e shard non disponibile. Oracolo indipendente da predizioni/etichette aggregate. PASS: somma su shard disgiunti e compatibili coincide con calcolo centralizzato, nessun doppio conteggio, nessun FULL con shard mancanti, nessuna metrica indefinita presentata come certa. Distinguere copertura della valutazione dalla consegna via rete. Misurare byte, tempo e differenza da media ingenua in simulazione.

## Hardware e privacy
4–5 schede e 3 PC con classificatore didattico o predizioni precompilate; solo immagini artificiali, niente valutazione degli studenti. Firmare manifest e risultati, quote e revisione. Anche piccoli aggregati possono rivelare dati: limitare pubblicazione di celle rare e non chiamare il riepilogo anonimo per default. Verifica delle prestazioni radio e del modello solo con prove distinte, nessuna misura dichiarata.

## Distinzione e fonte
UC-035 aggregati generici, UC-038 benchmark per dispositivo, UC-114 overlap, UC-182 valutazione blind, UC-210 generalizzazione fuori sito, UC-228 bias di connettività, UC-351 revisione tassonomie. UC-363 ricostruisce metriche non lineari di una popolazione distribuita, con denominatori e revisioni espliciti, senza media ingenua degli score. Riferimento: https://scikit-learn.org/stable/modules/generated/sklearn.metrics.classification_report.html . PHY LoRa congelato, MAC, driver e firmware invariati.
