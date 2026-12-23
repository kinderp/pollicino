# UC-425 — IoT rurale: aggregare volumi di cisterne con geometrie non lineari

**Stato (23 dicembre 2026):** proposta documentale, non implementata o collaudata. Difficoltà media software, medio-alta per misure fisiche. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema, attori e scenario Messina
Due orti scolastici ricevono informazioni di livello da recipienti di forma diversa. Anche con livello corretto, metà altezza non implica metà volume. Per una vasca conica ideale con punta in basso, V(h)=C*(h/H)^3; se la capacità C è 8 litri e l'altezza H è 20 cm, a 10 cm si ha 1 litro, non 4. In una vasca prismatica ideale di stessa capacità e altezza, a 10 cm si hanno 4 litri. Dati esclusivamente matematici. Un'altra insidia: con funzione non lineare la media del volume non è in generale il volume calcolato alla media dell'altezza. Per due campioni equispaziati a 0 e 20 cm nella vasca conica la media dei volumi campionati è 4 litri; il volume a livello medio 10 cm è 1 litro. Nessuna inferenza sulla curva continua.

Attori: docenti, piccoli recipienti da banco, logger con livello già qualificato, curatore delle curve livello-volume, collector e 3–5 relay volontari. Milazzo e Spadafora possono svolgere i banchi; Rometta raccoglie i riepiloghi tramite contatti opportunistici.

## Perché PollicinoNet e bearer
I nodi possono convertire localmente le altezze con il profilo esatto e trasmettere pochi contatori, invece di tutte le letture. DISCOVERY annuncia disponibilità e digest del profilo; EXACT lega il riepilogo a osservazioni, curva e versione; SEMANTIC spiega la qualità. LoRa per ID, stato e riepiloghi compatti entro budget verificato; BLE per scarico vicino; Wi-Fi/Internet o USB/SD/trasporto fisico per curve, letture grezze e riferimenti. Nessuna copertura intercomunale presunta.

## Regola candidata
Prima fase: campioni equispaziati in finestre disgiunte dello stesso recipiente e medesima curva, identificati da epoch/seq; calcolare V(h) per ogni campione valido, poi somma dei volumi e conteggio valido. La media campionaria è sum(V)/n. Conservare attesi, validi, ignoti, unità, curva/revisione, range, regola di interpolazione e arrotondamento, hash del blocco. Per profilo monotono validato e altezza in intervallo noto [h_min,h_max], trasformare anche gli estremi per ottenere limiti; aggiungere l'incertezza della curva prima di interpretare i risultati. Non estrapolare oltre il range né correggere retroattivamente con una curva successiva senza revisione autorizzata. Non fondere blocchi sovrapposti, curve o finestre incompatibili; copie identiche non aggiungono misure. Stati VERIFIED_PROFILE, INCOMPLETE, PROFILE_MISMATCH, OUT_OF_RANGE, UNKNOWN. Un valore campionario medio non è né volume erogato né inventario attuale; somma di cisterne diverse solo per snapshot temporalmente compatibili e senza doppio conteggio, fuori dal primo test.

## Software subito (proposto)
24 serie sintetiche (prisma, cono ideale e tabella monotona); campioni mancanti, valori fuori range, curve revisionate, riordino, duplicati e sovrapposizioni; oracolo centralizzato sui campioni validi. PASS: media dei volumi ricomposta coincidente con oracolo entro tolleranza predefinita; nessuna media delle altezze convertita erroneamente; intervalli e completezza dichiarati. Confrontare byte numerici, metadati e risultati, non prestazioni fisiche.

## Hardware
3–5 schede, due PC/logger e recipienti stabili a basso volume, riferimenti indipendenti con misurino graduato. Prima misurare a più altezze, verificare curva e incertezza, poi ripetere scambio dei riepiloghi. Elettronica a bassa tensione separata dall'acqua, supervisione adulta; nessuna pompa o valvola comandata. Misurare errore del riferimento, consegne e ritardi separatamente. 

## Privacy e sicurezza
Nessun consumo domestico, posizione di cisterne private o dato personale; profili e capsule autenticati, nessun comando operativo; dati sintetici o di banco autorizzato. Non è un sistema di allerta o gestione di riserve reali.

## Anti-duplicati e contesto
UC-323 affronta eco incerto e livello verificato (cita la necessità della geometria), UC-383 gli zeri verticali, UC-191 il bilancio di portata, UC-146 il budget idrico, UC-398 le medie temporali. Qui isoliamo la non commutatività fra trasformazione non lineare e aggregazione, con profilo versionato e sufficienza dei riepiloghi. Riferimento: https://www.txdot.gov/manuals/des/hyd/chapter-4--hydrology/section-15--glossary-of-hydrology-terms/stage-capacity-curve.html . Nessuna nuova garanzia approvata.
