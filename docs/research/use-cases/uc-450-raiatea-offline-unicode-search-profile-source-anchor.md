# UC-450 — Raiatea: ricerca Unicode offline con ancoraggio alla sorgente

**Stato (31 dicembre 2026):** proposta documentale, non implementata né collaudata. Difficoltà: media. PHY LoRa congelato, MAC, firmware e driver invariati. [Indice](INDEX-2026-12-31.md) · [Catalogo](CATALOG.md).

## Problema
Due laboratori indicizzano le stesse dispense con convenzioni Unicode differenti. La parola “caffè” può contenere una è precomposta o e + accento grave combinante. La ricerca letterale di byte può perdere un risultato valido. Ma una normalizzazione aggressiva può fondere simboli importanti: “x²” e “x2”, oppure “ℝ” e “R”. Lo studente deve ritrovare il termine, senza ottenere una formula modificata o una falsa citazione.
Unicode UAX #15 distingue equivalenza canonica e di compatibilità: https://www.unicode.org/reports/tr15/ . NFC/NFKC non sono politiche universali di equivalenza semantica; i campi matematici e gli identificatori di codice devono avere una politica specifica.

## Attori e scenario
Docenti/autori di informatica e matematica, revisore, due corpus Raiatea isolati a Milazzo e Rometta, cache a Venetico e relay volontari, query node e verificatore. Usare dispense originali o licenziate; nessuna interrogazione personale nel pilota.

## Perché PollicinoNet e bearer
Piccoli profili di ricerca e richieste viaggiano anche quando l'indice completo non è disponibile. LoRa: ID profilo e disponibilità di corpus/risposta, query sintetiche solo se autorizzate e entro budget; BLE: scambio locale di piccole risposte; Wi-Fi/LAN/Internet: indici, estratti, manifest, mapping; USB/SSD o trasporto fisico: corpus/indice autorizzati. DISCOVERY localizza una capacità, EXACT verifica bytes originali e ancore; un match normalizzato è un esito applicativo, non prova di identità EXACT, né equivalenza semantica.

## Modello candidato
Conservare il documento originale immutato con SHA-256 e ancore su byte originali (prima fixture testo UTF-8 semplice; PDF/HTML richiedono estrazione versionata e ancore separate, fuori scope del prototipo). Costruire indice derivato con profile_id = hash di Unicode/runtime version, normalizzazione, regole di tokenizzazione e tipo campo. Campi PROSE: NFC (e opzionale modalità più permissiva separata); TECH_LITERAL: confronto letterale nel primo prototipo, con eventuali suggerimenti separati e mai prova di identità. NFKC, rimozione accenti, casefold e confusabili sono modalità diverse; nessuna sostituisce la sorgente. Per risultati di ricerca normalizzati mantenere mapping esplicito da segmenti trasformati a range originali, rispettare confini di sequenze combinanti; quando ambiguo restituire un'ancora più ampia verificata oppure NEEDS_REVIEW. Non riusare l'offset normalizzato come offset UTF-8. Non fondere documenti sulla sola stringa normalizzata.
Record: query_id, field_kind, profile_hash, corpus_snapshot, source_hash, original_range, original_excerpt_hash, match_class=LITERAL|CANONICAL|SUGGESTION|UNKNOWN, evidence_status, revision. Se profilo non supportato, dichiarare incompatibilità o fallback esplicito; non affermare che il corpus non contiene il termine. Evitare hash pubblici di query di bassa entropia.

## Software immediato (proposta)
24 fixture Python con unicodedata, testi italiani e portoghesi originali, accenti composti/decomposti, superscritti, simboli matematici, codice case-sensitive, omografi tra alfabeti, offset multibyte, profili incompatibili, risposte tardive e duplicate. Verificare con byte slice dell'originale e gold standard creato prima delle prove: match canonici attesi per prosa; nessun falso match letterale in campi tecnici; ogni citazione EXACT ha hash/range valido; nessuna perdita silenziosa della sorgente; status UNKNOWN dove manca profilo o corpus. Misurare recall/precisione per profilo, mapping ambiguo, byte e falsi match. Non test eseguiti.

## Hardware e privacy
4–5 board, due PC/Pi, corpus fittizi, contatti disgiunti A→B→C. Prima scambiare hint e risultati piccoli; poi verificare recupero degli estratti via bearer ricco o fisico. Registrare byte/ritardi e accettazioni reali senza inferire copertura. Cifratura/autorizzazione per richieste riservate, log privi di query reali o identità, corpus autorizzati, niente esecuzione di codice importato, risultati non fidati finché non verificati.
## Novità
UC-065 fonde ranking, UC-115 mappa schemi, UC-305 verifica profili embedding, UC-288 protegge traduzioni e UC-423/447 verificano resa e accessibilità. Qui si studia la normalizzazione lessicale dipendente dal campo con mapping all'esatto testo originale e protezione contro falsi match di simboli; non è un nuovo formato di protocollo.
