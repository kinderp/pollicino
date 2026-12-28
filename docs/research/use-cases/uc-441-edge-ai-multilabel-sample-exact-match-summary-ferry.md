# UC-441 — Edge AI: valutare etichette multiple senza perdere gli errori congiunti

**Stato (28 dicembre 2026):** proposta documentale, non implementata né valutata. Difficoltà media–medio-alta. [Indice](INDEX-2026-12-28.md) · [Catalogo](CATALOG.md). PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema concreto
Un modello riconosce più proprietà contemporaneamente (es. rosso, circolare, metallico) di oggetti didattici. Le matrici di confusione per singola etichetta non dicono se tutte le proprietà di un oggetto sono corrette nello stesso momento.
Esempio sintetico: due oggetti hanno entrambi etichette vere A e B. Modello X restituisce AB e insieme vuoto; modello Y restituisce A e B. Entrambi hanno per ciascuna etichetta un vero positivo e un falso negativo. Hamming loss = 2/4 = 50% per entrambi, ma subset accuracy (insieme completo corretto) vale 1/2 per X, 0/2 per Y. Nessun modello reale valutato.

## Attori, scenario, PollicinoNet e bearer
Docenti, Romeo o PC/Pi per elaborazione locale di oggetti inerti, laboratori di Milazzo, Venetico e Rometta, Raiatea per manifest del protocollo, revisore, 4–5 board e relay volontari. Ogni laboratorio calcola errori **per oggetto** prima di aggregare. PollicinoNet porta conteggi piccoli attraverso incontri disgiunti; non servono le fotografie per ricostruire le metriche dichiarate. LoRa per coordinate, progresso e capsule entro budget; BLE per riepiloghi; Wi-Fi/Internet/SSD per manifest, modelli e dataset autorizzati. DISCOVERY per shard; EXACT per i riepiloghi canonici e identità integrale; SEMANTIC non è una valutazione.

## Modello matematico e sufficienza
Profilo: dizionario ordinato di L etichette, versione modello e runtime, soglie, insieme di campioni atteso disgiunto per shard, regola di annotazione e revisione. Nel pilot, per ogni campione con label complete, calcolare k = numero di etichette discordanti. Inviare istogramma h[0..L] dei valori k. N = somma h; subset accuracy = h[0]/N; Hamming loss = somma(k*h[k])/(L*N). Queste metriche valgono per la coorte completamente annotata con lo stesso dizionario; per N=0 sono indefinite. Istogrammi compatibili e disgiunti sono sommabili; non sommare shard sovrapposti, revisioni o dizionari incompatibili.
Per L=8 sono 9 contatori uint32 = 36 byte teorici, senza metadati, autenticazione o overhead. Controllare overflow, usare fallback capiente. Per campioni con label incomplete mantenere stato separato e contatori per numero di etichette ignote e mismatch noti; nessun ignoto diventa automaticamente negativo. Con M campioni attesi, K match completi noti, U campioni non risolti senza mismatch noto, i limiti conservativi della subset accuracy sono K/M e (K+U)/M (M>0, coorte e identità verificate); indicare completezza. Hamming sull'intera coorte non è dichiarata puntuale finché incompleta.
Non si ricostruiscono predizioni, immagini, co-occorrenze specifiche o tutte le metriche multilabel. I conteggi per classe possono viaggiare in un artefatto separato per altre domande.

## Software (proposto)
24 fixture e enumerazione di piccoli vettori di etichette: stessa marginale ma errori congiunti diversi, label mancanti, shard persi o sovrapposti, versioni/soglie diverse, duplicati, correzioni. Oracolo centralizzato con set Python e metriche scikit-learn su coorte completa. Accettazione: subset accuracy e Hamming identiche all'oracolo sulle coorti complete; limiti includono ogni completamento lecito; nessun doppio conteggio. Confrontare byte complessivi, CPU, completezza e richieste selettive rispetto alle predizioni individuali.

## Hardware (successivo)
Due PC/Pi, 4–5 schede, oggetti didattici e dataset pubblico autorizzato o sintetico; modello fisso e annotazioni indipendenti. Due incontri disgiunti per trasferire capsule e richieste. Misurare byte, ritardi, esiti applicativi e completezza; non attribuire vantaggi radio o AI senza benchmark. Nessuna azione robotica automatica.

## Privacy e sicurezza
Nessun volto, profilo individuale, voto o posizione degli studenti. Limitare accesso ai piccoli gruppi di campioni (anche aggregati possono rivelare informazioni), autenticare shard, proteggere dati/manifest privati, usare ID scoped e policy di cancellazione. Nessuna pretesa di anonimato dal solo uso di aggregati.

## Anti-duplicati e riferimenti
[UC-363](uc-363-distributed-ai-confusion-count-reconciliation-ferry.md): matrici di confusione e metriche per classificazione; [UC-426](uc-426-edge-ai-paired-model-correctness-contingency-ferry.md): esiti congiunti di due modelli; [UC-438](uc-438-edge-ai-distributed-selective-risk-coverage-ferry.md): astensioni; [UC-417](uc-417-edge-ai-distributed-score-histogram-roc-auc-ferry.md): punteggi per ROC-AUC. Nuovo quesito: sufficienza della distribuzione dei mismatch per campione in una classificazione a etichette multiple, che non è derivabile dalle sole marginali.
Riferimento: [scikit-learn, metriche multilabel](https://scikit-learn.org/stable/modules/model_evaluation.html).
