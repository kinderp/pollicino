# UC-456 — Edge AI: precisione positiva e frequenza degli eventi fra sedi

**Stato (2 gennaio 2027):** proposta documentale, non implementata né valutata. Difficoltà media–medio-alta. PHY LoRa congelato, MAC, firmware e driver invariati. [Indice](INDEX-2027-01-02.md) · [Catalogo](CATALOG.md).

## Problema e scenario Messina
Un modello Romeo riconosce componenti didattici difettosi simulati. Un laboratorio prepara metà oggetti difettosi, mentre in un altro soltanto l'1% lo è. Con sensibilità e specificità ipotetiche entrambe del 90%, su 10.000 oggetti con 50% positivi si attendono 4.500 veri positivi e 500 falsi positivi (precisione 90%); con 1% positivi, 90 veri positivi e 990 falsi positivi (precisione 8,33%). Il modello non è necessariamente cambiato. La precisione non va trasferita ingenuamente fra sedi; sono attese sintetiche, non risultati di Romeo.
Attori: docenti, worker PC/Pi, revisori della verità di riferimento, cache Raiatea, relay volontari presso Milazzo, Venetico, Spadafora, Rometta. Solo forme, oggetti inerti, dati artificiali o corpus autorizzati, mai persone.

## Perché PollicinoNet e bearer
Bastano piccoli conteggi per discutere la precisione positiva a frequenze ipotetiche diverse. DISCOVERY identifica round e profilo; EXACT lega conteggi, etichette di riferimento e manifest alla stessa versione; SEMANTIC spiega le proiezioni senza promuoverle a misure. LoRa per ID, quattro contatori e stati entro budget; BLE per riepiloghi; Wi-Fi/Internet/SSD/USB/trasporto fisico per dataset autorizzati e modello.

## Contratto candidato
Congelare modello, preprocessing, classe positiva, soglia e policy astensioni, shard disgiunti, protocollo di labeling e profilo di sito. Primo modello binario senza astensioni; scarti/ignoti espliciti, non contati come negativi. Ogni shard produce TP,FN,TN,FP, n_expected, n_valid, n_unknown, revision. Sensibilità s=TP/(TP+FN), tasso falsi positivi f=FP/(FP+TN). Precisione empirica TP/(TP+FP) se denominatore non nullo. Per frequenza target p dichiarata, precisione condizionale proiettata q(p)=s*p/(s*p+f*(1-p)), soltanto sotto ipotesi che i tassi condizionali si mantengano nel target. Se manca una classe di riferimento, nessuna stima completa; se denominatore zero, UNDEFINED. Frequenza target non si deduce dalla sola frazione di predizioni positive. Se ipotesi non verificata, CONDITIONAL_SCENARIO, non performance sul campo. Se dati target disponibili, confrontare con misura indipendente e riportare intervalli di incertezza e shift; non correggere automaticamente il modello.
Record: round_id, model_hash, threshold, policy_hash, source_shard, revision, TP/FN/TN/FP, unknown_n, scope, target_p, target_p_provenance, assumption, status. Deduplicare revisioni e vietare aggregazione di campioni sovrapposti.

## Software subito (proposta)
Python: 24 fixture candidate con classe rara/comune, dataset artificiali a tassi noti, denominatore nullo, classe assente, missing, revisioni, shift dei tassi e p agli estremi. Confrontare formula con enumerazione di popolazioni artificiali coerenti, verificare che casi con shift restino condizionati o siano invalidati, non dichiarare accuratezza target da soli conteggi sorgente. Contabilizzare overhead e completezza. Nessun test eseguito.

## Hardware e sicurezza
4–5 board, PC/Pi, eventuale Romeo fermo e oggetti geometrici etichettati; mantenere congelato il modello e verificare le etichette indipendentemente, poi trasportare le sintesi con ricevute applicative. Niente attuazione, screening di persone, valutazioni individuali o dati biometrici. Autorizzazione, integrità e minimizzazione dei conteggi (anche piccoli gruppi possono rivelare dati); nessuna prestazione radio o AI dichiarata.
## Distinzione
UC-363 ricompone metriche sulla popolazione osservata; UC-417 ordina punteggi per ROC-AUC; UC-418 standardizza condizioni di rete; UC-438 studia astensioni. Qui l'obiettivo è la precisione positiva condizionata a una prevalenza ipotetica e il limite della sua trasferibilità, non una nuova misura empirica. Formula generale di Bayes: https://www.ncbi.nlm.nih.gov/sites/books/NBK98249/table/appendix.t1/ (usata solo come analogia matematica non medica).
