# UC-379 — Ricostruzione EXACT: spazio temporaneo e ammissione del lavoro

**Stato:** proposta documentale, 8 dicembre 2026. Nessun test eseguito. Difficoltà medio-alta. Nessuna modifica a PHY LoRa congelato, MAC, firmware o driver.

## Problema, attori e scenario
Un laboratorio ha la versione V1 di un modello o di un archivio Raiatea e riceve un piccolo delta per V2. Il delta occupa poco, ma la ricostruzione può richiedere contemporaneamente base, output temporaneo, metadati e journal. Per esempio, con 70 MB liberi, un delta da 10 MB e un nuovo output da 90 MB non ci stanno insieme, anche se la trasmissione è piccola. Sono numeri didattici, non misure. Attori: sorgente, cache, destinatario, verificatore e relay volontari. Milazzo propone un aggiornamento a una cache scolastica a Rometta; un relay incontra un secondo host a Venetico in un'altra finestra. Non si presume copertura radio fra comuni.

## Perché PollicinoNet e bearer
Il vantaggio di trasmettere pochi bit dipende anche dalle risorse del destinatario. DISCOVERY può indicare una classe di spazio e disponibilità di rappresentazioni alternative; EXACT identifica base, delta e target con hash completi e manifest verificato; SEMANTIC descrive la categoria, non prova integrità. LoRa trasporta richieste, ID e stati piccoli compatibili con gli adapter esistenti; BLE per manifest locali; Wi-Fi/Internet/SSD/trasporto fisico per delta e contenuti. La ricostruzione avviene sull'host, non necessariamente sulla scheda.

## Ipotesi e contratto applicativo proposto
Il destinatario stima conservativamente il picco di spazio **aggiuntivo** rispetto all'occupazione corrente: input nuovi, staging di output, overhead temporaneo e margine. Non riconta la base già presente come spazio libero consumato, ma la protegge dalla cancellazione fino al commit. Se la stima non è disponibile, stato UNKNOWN o richiesta di rappresentazione alternativa. Riserva locale atomica per job, verifica disponibilità effettiva prima e durante il lavoro, rilascio dopo cleanup verificato; non fidarsi di una vecchia pubblicità del relay. Se disco pieno o crash: target non pubblicato, base e custodia preesistente preservate; ripresa o pulizia solo dei temporanei del job. Verificare hash e autorizzazione prima della pubblicazione; persistenza e atomicità dipendono dal filesystem e vanno testate. Stati: PENDING, DEFERRED_SPACE, RESERVED, STAGING, VERIFIED, COMMITTED, FAILED_RETRYABLE. La ricezione del delta non equivale al successo della ricostruzione.

## Software immediato
Fixture: 12 job sintetici in 3 cache, due rappresentazioni per target ove disponibili; filesystem temporaneo con quota simulata, due job concorrenti, crash in staging, ENOSPC, base mancante, delta corrotto, stima sottodimensionata. Confrontare ammissione per dimensione del download con ammissione per picco locale. Misurare byte trasferiti, picco osservato e job differiti. Accettazione: zero target parziali promossi a EXACT, zero basi protette eliminate, nessuna doppia prenotazione della stessa quota; ogni errore esplicito, hash finale corretto per i job completati. Nessun vantaggio quantitativo presunto.

## Hardware reale, sicurezza e privacy
3–4 schede e due PC con filesystem di prova a quota limitata, storage non produttivo e log indipendenti; prima prova software su file pubblici/sintetici, poi contatti separati con manifest LoRa e bulk Wi-Fi. Misurare byte, picco occupazione e ricevute applicative. Autenticazione dei manifest, limiti su dimensione espansa e lavoro, nessun inventario dettagliato o percorso privato diffuso, nessun disco di sistema riempito. Evitare segreti e dati personali.

## Originalità e fonti
UC-104 valuta delta e base esatta; UC-108 pressione delle code, UC-109 ritiro sicuro di repliche, UC-162 chiusura delle dipendenze, UC-373 collisioni del target. Qui si isola il picco temporaneo di ricostruzione e la prenotazione concorrente prima della pubblicazione. Esempio esterno del costo transitorio: [SQLite VACUUM](https://www.sqlite.org/lang_vacuum.html), non una prescrizione di SQLite per PollicinoNet. [Catalogo](CATALOG.md).
