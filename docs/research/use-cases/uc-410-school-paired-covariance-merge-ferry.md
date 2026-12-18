# UC-410 — IoT/edge AI: covarianza ricomponibile di coppie di misure

**Stato (18 dicembre 2026):** proposta documentale, nessuna implementazione o misura. Difficoltà media-alta. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema e attori
Tre laboratori osservano coppie di valori (per esempio temperatura e umidità della stessa postazione nello stesso istante). Vogliono calcolare come variano insieme senza spedire tutte le coppie. Due istogrammi marginali identici non conservano l'abbinamento: X=[1,2,3], Y=[1,2,3] ha correlazione +1; X=[1,2,3], Y=[3,2,1] ha correlazione -1, pur con identici istogrammi. La media delle correlazioni locali non è in generale la correlazione globale. Non è una prova causale.
Attori: logger accoppiato, docente, collector, verificatore e 3–5 relay volontari a Milazzo, Venetico e Rometta. Iniziare con dati sintetici e finestre disgiunte. Nodi studenti trasportano riepiloghi durante incontri distinti; nessun percorso RF diretto presunto.

## Perché PollicinoNet e bearer
Una domanda statistica può richiedere solo pochi momenti numerici, non il dataset. DISCOVERY per profilo e finestre; EXACT per bytes del riepilogo verificato e delle eventuali coppie raw; SEMANTIC per grafici e spiegazioni, non per inventare coppie. LoRa per piccoli aggregati o riferimenti entro budget attuale; BLE per configurazioni; Wi-Fi/Internet/USB per raw e audit. Calcolo sull'host, nessun cambio PHY.

## Contratto applicativo proposto
Definire universo, unità, cadenza, regola di abbinamento (ID campione comune o matching deterministico preregistrato con tolleranza e incertezza), versione, epoca, intervallo [start,end), origine autorizzata, blocchi disgiunti, conteggio atteso/osservato/valido, motivo delle esclusioni e hash. Prima prova: coppie intere, esattamente una X e una Y per sample_id, finestre disgiunte per sorgente, niente matching tra siti. Le lacune non diventano zero. Conflitti, profili incompatibili o overlap non risolvibili bloccano merge; i duplicati di uno stesso blocco si contano una volta. Riepiloghi per blocco conservati per consentire sostituzioni autorizzate senza sommare due versioni.
Sufficiente per covarianza e correlazione Pearson: n, Sx=sum(x), Sy=sum(y), Qx=sum(x*x), Qy=sum(y*y), P=sum(x*y). Sommare componente per componente solo su coppie valide, disgiunte e compatibili. Numeratore C=n*P-Sx*Sy; Vx=n*Qx-Sx*Sx, Vy=n*Qy-Sy*Sy; covarianza campionaria C/[n*(n-1)] se n>=2, Pearson C/sqrt(Vx*Vy) se entrambi positivi. Altrimenti UNDEFINED. In Python usare interi arbitrari e Fraction come oracolo; sulle schede specificare range, scala, overflow, formato e fallback prima dell'uso. Per float esplorare momenti centrati ricomponibili, non promettere uguaglianza bit-perfect tra ordini di merge.
Stati: COMPLETE_FOR_DECLARED_SET, PARTIAL_VALID_SET, INCOMPATIBLE, UNKNOWN, UNDEFINED. La correlazione di coppie valide osservate non rappresenta automaticamente tutte le coppie attese, né la provincia. Preservare distinzione tra dato mancante e coppia esclusa. Nessuna ricostruzione delle misure raw o affermazione EXACT del dataset.

## Software (proposta, non eseguito)
24 scenari a seed fissato con tre logger, duplicati, consegne fuori ordine, overlap, correzioni, n=0/1, varianza nulla, range grande e associazione invertita. Oracolo centralizzato su coppie ammesse: covarianza razionale identica, Pearson con tolleranza numerica dichiarata prima dei test; nessun risultato valido con denominatore nullo, nessun conteggio doppio. Confrontare raw+compressore standard contro riepilogo (incluse identità, profili, auth e recupero), byte, tempo e costo memoria. Un risultato negativo sulla convenienza è valido.

## Hardware, privacy, difficoltà
3–5 schede, due logger con coppie di sensori, riferimento indipendente e PC; provare calibrazione, abbinamento e conteggio rispetto allo storico locale, e soltanto dopo misurare ritardi e byte radio reali. Nessun dato su occupazione individuale, GPS personale o ambiente domestico; aggregati a bassa numerosità non sono anonimi, non pubblicare dati privati. Manifest autenticati, quote e gestione dei conflitti. Nessuna conclusione meteorologica o sanitaria automatica.

## Novità e fonte
UC-035 propone sketch generici; UC-125 ricerca candidati per join temporali fra archivi; UC-398 pondera una serie nel tempo; UC-407 conserva fasce marginali; UC-346 distingue osservazioni da consegne. Qui si preserva la struttura delle coppie con momenti incrociati e denominatori per ricostruire una statistica bivariata. Riferimento: P. Pébay, Sandia, 1 settembre 2008, https://www.sandia.gov/research/publications/details/formulas-for-robust-one-pass-parallel-computation-of-covariances-and-arbitr-2008-09-01/ .
