# UC-352 — Ricerca EXACT: risposte negative circoscritte e riapertura delle richieste

**Stato:** proposta documentale del 29 novembre 2026, non implementata né testata. Difficoltà media-alta. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema e scenario
Tre laboratori cercano un manuale pubblico o un pacchetto software di versione esatta. Una cache di Milazzo risponde «non presente»; una cache di Venetico, non ancora raggiunta, lo possiede. Un relay che interpreta il primo risultato negativo come assenza globale bloccherebbe una consegna utile. Ripetere incessantemente la stessa ricerca presso la medesima cache, invece, spreca opportunità di contatto.

Attori: richiedenti scolastici, cache autorizzate, eventuale editore autorevole per un catalogo delimitato, relay volontari, docente. Un relay di Rometta può raccogliere risposte in una sessione e consegnarle in un'altra, senza presupporre collegamento radio fra comuni. Nessun tragitto individuale viene raccolto.

## Perché PollicinoNet e contratto
Store-carry-forward permette di ricordare quali cache hanno già risposto senza chiudere una ricerca prima di incontrare altre fonti. DISCOVERY: hint opaco di risposta disponibile; EXACT: query risolta in identità esatta e risposta autenticata; SEMANTIC: «non trovato qui», «ricerca in corso», «assente nel catalogo X alla revisione Y», non «inesistente ovunque».

Schema logico (non formato radio): LookupEvidence={need_id, exact_query_key, responder_scope, authorization_scope, inventory_epoch, result_kind, issued_at, valid_until, clock_quality, signature, evidence_ref}. Stati: HIT_HINT, MISS_LOCAL, ABSENT_IN_COMPLETE_AUTHORIZED_SNAPSHOT, UNKNOWN/TIMEOUT, EXPIRED, DENIED_OR_UNDISCLOSED. Un MISS_LOCAL esclude solo la stessa interrogazione presso la medesima cache/epoca finché valido; mai altri nodi. Una risposta autorevole negativa riguarda soltanto il suo catalogo completo, non ogni cache esistente. Un timeout non prova assenza; una risposta negativa non è una revoca. Un nuovo epoch, un TTL scaduto/non verificabile o un annuncio positivo autorizzato riapre la ricerca. Non estendere la validità al ricevimento tardivo; in caso di orologio incerto non usare la risposta per sopprimere richieste. Conservare separatamente le richieste individuali di UC-349.

Bearer: LoRa per token e stati minimi compatibili con il profilo esistente, BLE per inventario locale, Wi-Fi/Internet per manifest completi e oggetti, SSD/trasporto fisico per cache. Nessun nuovo framing radio.

## Software immediato — proposto
Sei nodi virtuali, 24 richieste di oggetti pubblici sintetici, tre cache con snapshot versionati. Confrontare retry ingenuo, cache negativa globale errata e cache negativa circoscritta. Simulare: cache A risponde MISS e B HIT; cambio inventario; ritardo oltre TTL; timeout; epoca sconosciuta; falso MISS da soggetto non autorizzato; nuovo contenuto dopo un MISS; due utenti con permessi distinti; annullamento di una sola richiesta. Metriche: richieste ripetute allo stesso scope, consegne utili entro scadenza simulata, falsi blocchi, memoria e byte applicativi.
PASS: nessuna soppressione fuori scope, nessuna ricerca chiusa per sola assenza di risposta, nessun HIT usato senza controllo EXACT; scadenza/epoca riabilitano il tentativo e nessuna richiesta altrui viene annullata. Il confronto con la baseline deve usare le stesse finestre sintetiche.

## Prove fisiche e sicurezza
4–5 schede LoRa, 2–3 PC con cataloghi di prova, contatti separati A→relay→B; verificare esiti applicativi e richieste duplicate con log indipendenti. Misurare solo ciò che è realmente osservato; niente risultati radio presunti. Quote per scope e per query, firme, anti-replay, scadenze, risposta indistinguibile per oggetti riservati o negati (primo prototipo solo contenuti pubblici approvati), niente pubblicazione di hash di segreti a bassa entropia o cronologie personali. I relay non decidono i permessi. Controlli e budget radio già vigenti.

## Differenza e fonte
UC-024 descrive il rendezvous; UC-107 la freschezza di una copia positiva; UC-138 la non consegna di un job; UC-143 la liveness; UC-152 differenze inventariali; UC-349 aggrega richieste. Qui si riusa **una risposta negativa circoscritta** senza concludere assenza globale né perdere richieste legittime. Analogia, non implementazione DNS: RFC 2308 §§2–5, https://www.rfc-editor.org/info/rfc2308/ (scope delle risposte negative e TTL).
