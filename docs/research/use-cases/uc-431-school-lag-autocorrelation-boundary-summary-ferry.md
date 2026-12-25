# UC-431 — IoT/Romeo: autocorrelazione a ritardi prefissati da blocchi distribuiti

**Stato (25 dicembre 2026):** proposta documentale, non implementata/testata. Difficoltà media software, medio-alta in acquisizione. PHY LoRa congelato, MAC, firmware e driver invariati. [Indice](INDEX-2026-12-25.md) · [Catalogo](CATALOG.md).

## Problema, attori e scenario
Un logger di luminosità in un orto scolastico o un banco Romeo produce una lunga serie temporale. Vogliamo sapere se i valori si ripetono a un certo intervallo, senza trasferire tutta la serie. Due serie con la stessa media e distribuzione (1,3,1,3 e 1,1,3,3) hanno struttura temporale diversa. L'autocorrelazione confronta un valore con quello della stessa serie a distanza di k campioni; non implica causalità e non certifica un periodo fisico.
Docenti di informatica e scienze, logger fisso, collector, 3–5 board in laboratori autorizzati di Milazzo, Venetico e Rometta. Un logger per serie, relay studenti in incontri distinti; non concatenare stazioni diverse. Iniziare con LED o segnali numerici su banco, nessun comando robot remoto.

## Perché PollicinoNet e bearer
Per rispondere a una domanda statistica prefissata si può trasmettere un riepilogo ricomponibile. LoRa per hint DISCOVERY e aggregati piccoli nel budget esistente; BLE per configurazioni vicine; Wi-Fi/Internet o USB/SD/trasporto fisico per raw, manifest, riferimento e audit. EXACT tutela i byte del riepilogo, non implica ricostruzione dei dati originali. SEMANTIC solo grafici/spiegazioni.

## Riepilogo candidato
Profilo: stream, epoca, intervallo di indici, cadenza uniforme verificata, unità, quantizzazione, insieme di ritardi K fissato prima (es. 1,2,4), validità, hash e revisione. Per ogni blocco memorizzare n, somma S, quadrati Q; per ciascun k, numero m_k di coppie valide, somme L_k e R_k dei primi e secondi termini delle coppie, prodotti P_k; primi/ultimi max(K) campioni con indice e stato di validità. Per blocchi contigui compatibili dello stesso flusso, sommare e aggiungere tutte le coppie a distanza k che attraversano il confine, una volta sola. Conservare bordi corretti anche se blocco corto; non comprimere gli indici in presenza di lacune. Rifiutare overlap ambiguo, profilo incompatibile o conflitti di revisione; deduplicare per ID/manifest.
Per una finestra completa N e media mu=S/N, l'autocorrelazione campionaria nel profilo NIST è r_k=(P_k-mu*(L_k+R_k)+m_k*mu^2)/(Q-S^2/N), con m_k=N-k. Denominatore zero o k>=N -> indefinita. Con lacune non chiamare il risultato autocorrelazione della serie completa: riportare coppie valide/attese e sospendere r_k canonico; un diverso stimatore su coppie disponibili richiede profilo esplicito, non è questo contratto. Interi/range controllati per somme e prodotti, calcolo razionale o tolleranza numerica dichiarata. Non scegliere il ritardo dopo aver visto i risultati della prova decisiva.

Esempio completo: [1,3,1,3] ha media 2; r_1=-3/4 e r_2=2/4. [1,1,3,3] ha media 2; r_1=1/4 e r_2=-2/4. Sono calcoli illustrativi, non misure. Per k=2, le coppie attraverso una divisione [1,3]|[1,3] sono essenziali.

## Software subito (proposto, non eseguito)
24 sequenze sintetiche e enumerazione di sequenze brevi, partizioni con blocchi più corti del ritardo, arrivo invertito, gap, sovrapposizioni, epoche, costante, overflow. Confrontare somme e prodotti con oracolo centralizzato; verificare associatività su blocchi contigui, deduplica dei blocchi, r_k coincidente entro tolleranza sul profilo completo, nessuna metrica canonica per finestre incomplete. Confrontare dimensione serializzata con raw e compressione classica, includendo bordi e metadati; il risparmio non è garantito per serie corte o K grandi.

## Hardware reale successivo
Logger con campionamento e clock verificabili, sorgente periodica sicura (LED o segnale a bassa tensione), riferimento indipendente, 3–5 board con host. Inviare riepiloghi durante incontri controllati e conservare raw locale per audit. Misurare byte, completezza, ritardi, profilo di campionamento e costo CPU; niente deduzioni su comportamento fisico senza riferimento.

## Privacy e sicurezza
Serie artificiali o sensori non personali; no audio/immagini di persone, traiettorie o dati domestici. Riepiloghi e bordi possono rivelare dati: minimizzare finestre e autorizzare accesso, autenticare manifest e prevenire replay; digest non è autenticazione. Nessuna allerta o diagnosi automatica.

## Novità e riferimenti
[UC-410](uc-410-school-paired-covariance-merge-ferry.md) usa coppie contemporanee; [UC-125](uc-125-delay-tolerant-cross-sensor-correlation-join-query.md) interroga archivi differenti; [UC-395](uc-395-school-wind-gust-cross-window-summary-ferry.md) ricompone medie mobili; [UC-428](uc-428-school-adjacent-state-transition-matrix-merge-ferry.md) conta stati discreti adiacenti; [UC-371](uc-371-school-vibration-sampling-alias-evidence-ferry.md) tratta aliasing. Qui si preservano prodotti a ritardi numerici prefissati della stessa serie, inclusi confini, per autocorrelazione con media globale.
Riferimento: [NIST Engineering Statistics Handbook — Autocorrelation](https://www.itl.nist.gov/div898/handbook/eda/section3/eda35c.htm). Nessuna implementazione approvata.
