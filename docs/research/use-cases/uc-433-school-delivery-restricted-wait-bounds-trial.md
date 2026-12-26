# UC-433 — Rete scolastica: attesa limitata alla scadenza e consegne non osservate

**Stato (26 dicembre 2026):** proposta documentale, non implementata né collaudata. Difficoltà media software, medio-alta per la prova fisica. PHY LoRa congelato, MAC, firmware e driver invariati. [Indice](INDEX-2026-12-26.md) · [Catalogo](CATALOG.md).

## Problema, attori e scenario Messina
Confrontare la latenza media dei soli messaggi consegnati premia talvolta una politica che perde o ritarda molti messaggi. In una campagna fittizia di 10 messaggi per politica, con orizzonte H=10 minuti, A consegna 4 messaggi al minuto 1 e gli altri 6 risultano verificatamente non consegnati entro H; B consegna tutti al minuto 4. La media condizionata alla consegna è 1 contro 4, ma la media dell'attesa troncata a H è 6,4 contro 4 minuti. Non è una misura LoRa. Se invece i sei esiti sono ignoti per perdita di log, non possiamo assegnare loro automaticamente H.

Attori: docente coordinatore, sorgente e destinatario con registri di riferimento, collector e 4–6 board. Banco iniziale a Milazzo; poi checkpoint scolastici autorizzati a Venetico, Spadafora e Rometta con volontari che custodiscono e inoltrano durante incontri disgiunti, senza tracciare spostamenti o presumere copertura radio diretta.

## Perché PollicinoNet e bearer
Lo store-and-forward permette consegne differite e recupero tardivo delle prove. DISCOVERY per ID di campagna, richieste e stato sintetico; EXACT per registri, manifest e ricevute applicative. LoRa per piccoli rapporti entro budget verificato, BLE per manifest, Wi-Fi per log completi, Internet opzionale come braccio separato, USB/SD o trasporto fisico per riconciliazione. SEMANTIC non è prova di consegna.

## Modello candidato
Fissare prima una coorte di oggetti distinti, istante di ammissione e orizzonte H per ciascuno, definizione di consegna come prima accettazione applicativa verificata, e fonte temporale con incertezza. Per ogni oggetto, X=min(T,H), T=tempo alla consegna (infinito se mai consegnato). Se un evento entro H è verificato, X è il tempo (o intervallo temporale); se un registro completo dimostra nessuna accettazione entro H, X=H. Se l'assenza di log impedisce di determinare l'esito, X appartiene a [L,H], con L=ultimo limite inferiore comprovato o zero. Una ricevuta arrivata tardi può provare una consegna avvenuta prima: usare il tempo dell'accettazione, non della ricevuta. Deduplicare per ID di oggetto/campagna e non per payload.
Somma degli estremi divisa per N dà un intervallo conservativo per la media della coorte; riportare anche consegne entro H (limiti), percentuale di esiti ignoti e media condizionata alle consegne osservate. Nessuna stima Kaplan–Meier automatica per assenza di evidenza; servirebbero tempi e ipotesi di censura giustificate. Confronti fra politiche con coorti e H comparabili e condizioni prefissate.

## Prove software proposte
24 scenari sintetici: completezza, esiti ignoti, consegna al confine H, ricevute tardive, riavvio, duplicati, clock incerto. Oracolo centralizzato su verità simulata; enumerazione delle completazioni brevi per verificare limiti. Successo: media vera sempre compresa nei limiti e valore esatto con evidenza completa; nessun esito ignoto trasformato in perdita. Confrontare byte e risultati rispetto alla media dei soli consegnati.

## Hardware e misure necessarie
4–6 schede e due host, orologio di riferimento o intervalli temporali validati, oggetti fittizi, contatti controllati e successivi. Misurare tempi di accettazione, disponibilità dei log, byte e consegne; non dedurre PDR, portata o energia da esiti applicativi. Nessuna modifica fisica o prova distruttiva.

## Privacy e sicurezza
ID temporanei di campagna, aggregati di sede, autenticazione e autorizzazione delle ricevute da validare, conservazione breve dei registri; nessun GPS, nominativo o classifica individuale.

## Distinzione e riferimenti
[UC-178](uc-178-observation-denominator-missing-log-audit-courier.md) tratta denominatori e log mancanti; [UC-195](uc-195-cross-hop-latency-budget-attribution-courier.md) attribuisce i ritardi alle fasi; [UC-228](uc-228-connectivity-induced-sampling-bias-audit.md) tratta bias delle osservazioni; [UC-418](uc-418-school-stratified-relay-delivery-comparison-ferry.md) stratifica il confronto; [UC-430](uc-430-school-temporal-shared-capacity-cut-trial.md) delimita capacità. Qui l'oggetto specifico è il tempo alla consegna troncato con limiti per esiti ignoti. Riferimento metodologico: NIST, https://www.itl.nist.gov/div898/handbook/apr/section1/apr131.htm (censura a destra, distinta dalla perdita di evidenza). Nessun test eseguito.
