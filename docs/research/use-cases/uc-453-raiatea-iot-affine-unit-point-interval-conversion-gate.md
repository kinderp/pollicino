# UC-453 — Raiatea/IoT: conversione verificata di temperature assolute e differenze

**Stato (1 gennaio 2027):** proposta documentale, non implementata né collaudata. Difficoltà media. PHY LoRa congelato, MAC, firmware e driver invariati. [Indice](INDEX-2027-01-01.md) · [Catalogo](CATALOG.md).

## Problema concreto
Una dispensa inglese riporta 68 °F come temperatura e un aumento di 18 °F. La prima equivale a 20 °C, il secondo a una differenza di 10 °C (10 K). Applicare lo stesso offset alla differenza produce un numero errato. Anche l'AI può riconoscere il simbolo dell'unità senza capire se indica un punto su una scala o un intervallo. Rischio per laboratori che combinano dataset IoT, manuali tecnici e materiale didattico multilingue offline.

## Attori e scenario
Docenti, autori Raiatea, logger e dataset scolastici, revisore scientifico, cache locale, 3–4 schede e relay volontari presso checkpoint autorizzati di Milazzo, Venetico, Spadafora e Rometta. Solo dispense originali/licenziate e dati artificiali nella prima fase. Nessuna collaborazione o copertura radio presunta.

## Perché PollicinoNet e bearer
I nodi possono scambiarsi piccoli profili di conversione versionati e richieste mirate, non interi manuali. LoRa per ID profilo, fatto tipizzato e richiesta di chiarimento entro budget; BLE per profili piccoli; Wi-Fi/Internet/USB/SD o trasporto fisico per fonti e dataset esatti. DISCOVERY per trovare profili, EXACT per byte originali e derivati verificabili, SEMANTIC per spiegazione non autorevole. Il livello applicativo decide il significato.

## Contratto e regole
Quantity=(source_hash, anchor, literal, numeric_value, unit, quantity_kind, uncertainty_kind, precision, profile_hash, revision). quantity_kind = TEMPERATURE_POINT | TEMPERATURE_INTERVAL | UNKNOWN. ConversionProfile include domain, exact rational scale, offset per POINT, target unit, rules/version and approval. Per x in °F: point_C=(x-32)*5/9; interval_C=x*5/9. Da °C a K: punto +273,15; intervallo invariato. Un'incertezza assoluta espressa come ampiezza usa solo il fattore di scala, non l'offset; altre rappresentazioni di incertezza richiedono profilo esplicito. Conservare segno e arrotondamento dichiarato; non inventare precisione. Rifiutare temperatura termodinamica sotto 0 K nel modello di temperature ordinarie; gli intervalli negativi sono ammessi. Due punti si sottraggono per ottenere un intervallo; punto + intervallo dà un punto. Somma di punti non supportata dal contratto minimo (una media esplicita con pesi normalizzati è operazione diversa). Non dedurre il tipo dal simbolo o dalla sola grandezza numerica.

Se il tipo o il profilo manca, NEED_CONTEXT; se conflitto, REVIEW_REQUIRED. Pubblicare solo derivati APPROVED, conservando il testo originale immutabile e ancore; non riscrivere citazioni. Un hint corto non prova identità. Revisioni invalidano derivati interessati, senza cancellare storia. Nessun uso per dosaggi, controllo industriale o soglie operative.

## Software ora
Python con Fraction o Decimal a precisione esplicita: 24 fixture per punti, intervalli, uncertainty, negative delta, zero assoluto, profili sconosciuti, testo ambiguo, arrotondamento e revisione. Baseline ingenua unica formula vs conversione tipizzata. Criteri: esempi esatti entro politica di arrotondamento, rifiuto delle ambiguità, round-trip razionale, invarianti di tipo e ancoraggio, idempotenza delle revisioni. Misurare errori e byte applicativi con overhead e profilo incluso. Test proposti, non eseguiti.

## Hardware, privacy e limiti
Due PC/Pi e 3–4 board; provare consegne disgiunte di profili e capsule sintetiche, rifiuto offline con profilo mancante, recupero tramite BLE/Wi-Fi. Termometri idonei opzionali solo per osservazioni didattiche; conversione matematica non certifica strumenti. Misurare consegne e byte reali. Niente dati degli studenti o query private in chiaro; autorizzazioni, manifest autenticati, controllo versioni, fonti con licenza, nessun codice non fidato eseguito.

## Differenze e riferimento
UC-249 riguarda schemi compatti, UC-115 mapping di metadati, UC-369 conversione colli/unità, UC-392 prezzi unitari, UC-393 basi massa/volume, UC-450 normalizzazione Unicode. Qui si distinguono operazioni affini e lineari in base al tipo di quantità, preservando sorgente e incertezza. NIST, https://www.nist.gov/pml/special-publication-811/nist-guide-si-appendix-b-conversion-factors/nist-guide-si-appendix-b9 (Temperature e Temperature Interval). Nessuna implementazione o misura.
