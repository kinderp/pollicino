# UC-419 — DNA/DNATrace: donazione di computer con rilascio verificato dei supporti

**Stato (21 dicembre 2026):** proposta documentale, non implementata né testata. Difficoltà media software, alta per validazione fisica e governance. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema e scenario
Un laboratorio scolastico di Milazzo necessita di computer per Linux. Un ente o laboratorio autorizzato a Rometta possiede PC dismessi funzionanti; un laboratorio a Venetico può eseguire controlli. La disponibilità del computer non significa che sia trasferibile: i supporti possono ancora contenere dati del precedente proprietario. Anche un PC senza disco può essere utile se viene pubblicato come tale. DNA deve distinguere un match condizionato da un bene effettivamente rilasciabile.

Attori: proprietario autorizzante, tecnico adulto, revisore responsabile, scuola destinataria, DNA per matching, eventuale DNATrace per storia non personale dell'asset, Raiatea per procedure pubbliche, cache e relay volontari. Gli studenti trasportano solo capsule autorizzate durante normali spostamenti, non supporti contenenti dati privati. Trasporto fisico dei PC da parte di adulti incaricati.

## Perché PollicinoNet e bearer
Inventari, esigenze hardware, esiti e richieste di verifica sono piccoli e tollerano ritardo. DISCOVERY: categoria PC, capacità grossolana e stato condizionato; EXACT: manifest autorizzato, evidenze di rilascio e revisione; SEMANTIC: suggerimenti di riuso, non autorizzazione. LoRa per annunci e riferimenti compatibili con budget esistente; BLE per check locale autorizzato; Wi-Fi/Internet o USB gestita per documenti riservati solo fra responsabili; trasporto fisico per PC già rilasciati. Nessun collegamento intercomunale presunto.

## Gate applicativo candidato
Separare compatibilità, proprietà, inventario dei supporti e autorizzazione al rilascio. Asset alias e revisione, elenco di supporti attesi/rilevati con alias privati, stato di ogni supporto (non verificato, rimosso e trattenuto dal proprietario, processo documentato e validato da responsabile, rifiutato), evidenza e autorità, policy e validità. Anche supporti integrati devono essere considerati. Stati asset: OFFER_CONDITIONAL, HOLD, RELEASE_APPROVED, HANDED_OVER; sostituzione di un supporto o nuova revisione invalida l'approvazione precedente. Il custode autorizzato verifica il bene e la revisione localmente prima del rilascio; cache disconnesse non possono sapere di ogni revoca successiva, quindi non autorizzano autonomamente l'handoff. Nessuna approvazione se inventario ignoto o non riconciliato. Un attestato firmato è una dichiarazione verificabile, non prova fisica di irrecuperabilità. Separare ricevuta del messaggio e consegna del computer.

Riferimento: NIST SP 800-88 Rev. 2 (26 settembre 2025), https://csrc.nist.gov/pubs/sp/800/88/r2/final, programma di sanitizzazione dei supporti e decisioni basate sul rischio. Il caso non implementa procedure di cancellazione né certifica conformità.

## Test software proposto
18 inventari artificiali, due autorità e tre cache; supporti sostituiti, mancanti, integrati, verbali discordanti, aggiornamenti tardivi, offerte duplicate, PC senza disco, rilascio non autorizzato, firme simulate/non valide. Oracolo: nessun rilascio se uno dei gate non è soddisfatto per la revisione verificata; nessun match provvisorio scambiato per rilascio. Nessun test eseguito.

## Hardware e sicurezza
4–6 board, 2 PC, inventari cartacei o QR sintetici, case vuoti e supporti di prova senza dati reali. Consegna dimostrativa fra checkpoint, misurare messaggi, tempi, esiti del gate e corrispondenza inventario fisico. Prima di qualsiasi uso reale servono proprietà e procedure approvate, tecnico qualificato e validazione adeguata al tipo di supporto, inclusi eventuali supporti non rimovibili; in assenza, quarantena. Nessuna cancellazione distruttiva nel prototipo. Non circolano seriali completi, credenziali, contenuti o nominativi; manifest autenticati e accesso ristretto, retention limitata, minori mai coinvolti nel trattamento di dati del donatore.

## Anti-duplicati
UC-043 e UC-344 coprono scambio e riuso; UC-139 audit delle copie dopo tombstone; UC-294 ingresso di un supporto usato come bearer; UC-322 cambio di custode di una scheda PollicinoNet. Qui l'asset è un computer generico donato per riuso e il match DNA è subordinato a inventario completo dei supporti, rilascio e verifica della revisione fisica, non alla migrazione delle code di un relay.
