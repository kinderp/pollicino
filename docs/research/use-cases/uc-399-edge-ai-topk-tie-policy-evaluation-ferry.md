# UC-399 — Edge AI: pari merito alla soglia top-k e valutazione riproducibile

**Stato (14 dicembre 2026):** proposta documentale, non implementata né testata. Difficoltà media software, medio-alta verifica runtime. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema concreto
Due PC valutano un modello di classificazione di componenti robotici. Top-k significa scegliere le k classi con punteggio maggiore. Se più classi hanno lo stesso punteggio alla soglia, due runtime possono selezionare insiemi diversi anche con identici punteggi. Esempio artificiale: A=90, B=70, C=70, k=2, etichetta corretta C. A+B produce un errore top-2, A+C un successo. Non è un miglioramento del modello: cambia la scelta al pari merito.

## Attori e scenario
Laboratori di informatica/robotica a Milazzo, Venetico e Rometta, coordinatore, revisore, cache AI/Raiatea e 4–5 relay volontari degli studenti. Oggetti inerti e dati sintetici, eventuale Romeo solo come data mule o fonte di immagini non personali. Nessun controllo robotico via LoRa.

## Perché PollicinoNet e bearer
Un manifest della regola di valutazione e piccoli conteggi viaggiano anche senza connessione continua; vettori di punteggi, dataset e modelli seguono via link ricchi. DISCOVERY annuncia benchmark/risultati disponibili; EXACT lega round, modello, runtime, tassonomia, profilo numerico, k, policy del pari merito e risultato; SEMANTIC è una spiegazione umana, non una metrica certificata. LoRa per hint e riepiloghi, BLE per sincronizzazione locale, Wi-Fi/Internet/SSD per artefatti completi.

## Regola proposta e limiti
Congelare una policy prima del round: esempio per punteggi interi codificati, ordinare per (-score, canonical_class_id) e scegliere i primi k; identificativi stabili indipendenti dall'ordine locale delle classi. Separare un eventuale profilo diagnostico tie-inclusive (tutte le classi a pari merito alla soglia, quindi anche più di k) da top-k convenzionale. Contare casi ambigui e conservare score/cutoff necessari o un riferimento esatto per revisione. Non equiparare valori arrotondati nell'interfaccia a parità effettiva; NaN, k invalido, classi mancanti, score non comparabili -> rifiuto. Scarti numerici fra runtime non sono risolti dalla sola regola di spareggio. Non aggregare round con policy diverse.

## Software da provare
24 vettori artificiali e 3 worker virtuali: permutazione classi, parità alla soglia, near-ties, NaN, missing, k=1/k=n, duplicati, ritardi e profili discordanti. Oracle Python su interi ordinati per ID canonico; baseline selezione nativa (se PyTorch disponibile) e round senza tie. PASS: risultato canonico invariato per permutazione con vettori semanticamente identici; nessuna aggregazione fra policy incompatibili; nessuna metrica falsa da campioni mancanti. Registrare conteggi corretti/totali per partizioni disgiunte, pari merito e rifiuti. Non dichiarare prestazioni AI reali.

## Hardware da provare
4–5 schede, 2–3 PC/Raspberry Pi, modello toy locale e immagini di oggetti inerti se autorizzate. Confrontare output grezzi, rappresentazione numerica e top-k, separare eventuali differenze di inference dalle policy e dai problemi di trasporto; misurare soltanto in prova reale.

## Privacy e sicurezza
Nessun volto, voto o dato personale, dataset sintetici/licenziati; versioni e manifest autenticati come requisito, non garanzia dimostrata; niente codice remoto non fidato, import isolato; quote e controllo replay. Non utilizzare per decisioni sugli studenti o sicurezza robotica.

## Distinzione e fonti
UC-038 valuta runtime e modelli; UC-085 negozia varianti; UC-127 lega inferenze a provenienza; UC-182 protegge holdout; UC-210 verifica generalizzazione; UC-279 riguarda import sicuro; UC-305 compatibilità embedding; UC-363 ricompone matrici di confusione. Qui il nuovo gate è la definizione e conservazione della semantica del pari merito alla soglia top-k prima di calcolare e fondere i punteggi.
[PyTorch torch.topk](https://docs.pytorch.org/docs/stable/generated/torch.topk.html) documenta la non garanzia di stabilità degli indici a pari merito. [PollicinoNet](../pollicinonet.md). Nessuna misura o test del repository eseguito.
