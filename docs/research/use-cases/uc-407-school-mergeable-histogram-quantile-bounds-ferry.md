# UC-407 — IoT: istogrammi ricomponibili e percentili con limiti espliciti

**Stato (17 dicembre 2026):** proposta documentale, non implementata né testata. Difficoltà media software, medio-alta per la comparabilità fisica. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema concreto
Tre laboratori misurano temperature con la stessa cadenza e vogliono ricavare il 90° percentile dell'insieme dei campioni validi. Un percentile descrive la posizione di un valore nella sequenza ordinata. La media dei percentili locali non dà in generale il percentile globale, neppure pesandoli per numerosità. Un istogramma conserva quanti valori ricadono in ogni fascia: piccoli conteggi si sommano invece di trasmettere tutte le misure.
Esempio sintetico: A=[1,2,3], B=[20,21,22,23,24,25,26]. Con rango ceil(0.9*N), p90 locali 3 e 26; p90 globale 25. Con fasce [0,10), [10,20), [20,30) i conteggi aggregati sono [3,0,7]; sappiamo che il p90 è in [20,30), non il valore esatto 25.

## Attori e scenario Messina
Logger e docenti in laboratori autorizzati di Milazzo, Rometta e Venetico; collector e 3–5 schede relay studenti. Definire prima se l'insieme rappresenta campioni di più postazioni, oppure un singolo sito su finestre disgiunte: non chiamare il primo «temperatura locale» né «media provinciale». Nel pilot usare campionamento uguale e misure didattiche, senza GPS personale.

## Perché PollicinoNet e bearer
DISCOVERY annuncia finestre/profili; EXACT verifica i byte dei riepiloghi e degli eventuali blocchi raw; SEMANTIC mostra grafico e intervalli, non dati ricostruiti. LoRa trasporta piccoli vettori di conteggi o digest e richieste entro budget; BLE recupera configurazione o dati locali; Wi-Fi/Internet/USB/trasporto fisico trasferiscono serie grezze e manifest. Una cache conserva i riepiloghi fino al successivo contatto.

## Contratto proposto
HistogramSegment(stream_alias, epoch, interval, occurrence_ids_or_partition_proof, profile_hash, unit, bin_edges, count_per_bin, underflow, overflow, valid_count, expected_count, unknown_count, revision, raw_hash). Convenzione delle fasce [a,b), contatori di interi non negativi; profili di misura, arrotondamento, popolazione e regole di campionamento espliciti. Accettare solo segmenti disgiunti o disgiunzione verificata delle occorrenze; ritrasmissione identica idempotente, revisione sostituisce e non si somma, conflitto quarantinato. Non riclassificare esattamente fasce incompatibili se si perde informazione; aggregare solo bordi coincidenti o coarsening esatto verificato. Il rango cade nella prima fascia la cui cumulata raggiunge ceil(q*N), con q in (0,1]. Se manca parte della popolazione dichiarare risultato sui campioni validi e copertura, non percentile dell'insieme atteso. Under/overflow danno limiti aperti quando applicabili. Non interpolare un valore puntuale senza dichiarare ipotesi; il conteggio può essere esatto, il percentile raw generalmente no.

## Esperimento software immediato
Python, 24 scenari sintetici con segmenti di diversa numerosità, bordi, campioni mancanti, duplicati, sovrapposizioni, overflow, revisioni fuori ordine e profili incompatibili. Confrontare conteggio centralizzato, percentile raw nearest-rank e merge; misurare bytes inclusi manifest, RAM e ampiezza della fascia. Accettazione: conteggi uguali al riferimento su popolazione qualificata; percentile raw sempre contenuto nella fascia dichiarata; nessun falso completo o confronto incompatibile. Confrontare trasmissione raw compressa, percentili locali (baseline negativa) e istogrammi. Preregistrare prima della futura prova scientifica.

## Hardware, privacy e limiti
3–4 schede, due logger di temperatura e riferimento indipendente; provare prima serie identiche pre-caricate poi misure reali in ambiente ordinario. Registrare consegne applicative, byte, ritardi e completezza, confrontando i log locali. Nessun dato su presenze o abitazioni; aggregati solo ambientali e autorizzati; manifest autenticati, quote su numero di fasce e valori, nessuna conclusione meteo operativa. Nessuna prestazione radio o accuratezza fisica dichiarata.

## Anti-duplicati e riferimento
[UC-249](uc-249-schema-bound-compact-sensor-facts.md) compatta fatti con schemi; [UC-395](uc-395-school-wind-gust-cross-window-summary-ferry.md) usa bordi per finestre mobili; [UC-398](uc-398-school-irregular-sampling-time-weighted-summary-ferry.md) ricompone integrale e durata; qui si ricompone una distribuzione e si esplicita l'incertezza del rango. Riferimento tecnico: [Prometheus, Histograms and summaries](https://prometheus.io/docs/practices/histograms/), consultato il 17 dicembre 2026, distingue aggregabilità dei conteggi da quella dei quantili. Nessuna dipendenza Prometheus richiesta.
