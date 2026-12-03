# UC-365 — DNA: restituire un bene in una biblioteca scolastica diversa anche offline

**Stato:** proposta del 3 dicembre 2026; non implementata né testata. Difficoltà media-alta. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema concreto, attori e scenario messinese
Un libro preso in prestito in una biblioteca scolastica di Milazzo viene riconsegnato a un punto convenzionato di Venetico che non ha Internet. Il punto può attestare di aver ricevuto la specifica copia, ma la biblioteca proprietaria non lo sa ancora e il libro non è necessariamente disponibile per un nuovo prestito. Due copie con lo stesso ISBN non sono lo stesso bene. Attori: biblioteche proprietarie e riceventi, docenti autorizzati, custode del trasporto, DNA come vista delle opportunità, relay volontari, destinatario del prestito rappresentato da un token fittizio. Scenario con istituti ipoteticamente convenzionati anche a Rometta/Spadafora; nessuna copertura radio presunta. Generalizzare a calcolatrici, kit, strumenti non pericolosi; nessun pagamento o sanzione nel pilot.

## Perché PollicinoNet e bearer
Le attestazioni piccole viaggiano fra checkpoint in store-and-forward, mentre il bene può viaggiare in modo indipendente. DISCOVERY: bene da trasferire, senza nominativo; EXACT: identificatore della copia, prestito, policy e ricevute; SEMANTIC: spiegazione dello stato e possibilità di nuovo prestito, non autorità.
- LoRa: richiesta, token di restituzione, stato e digest di prova se compatibili con profilo e budget.
- BLE/QR: scansione locale della copia, sincronizzazione in prossimità.
- Wi-Fi/Internet: cataloghi, prove di condizione autorizzate e sincronizzazione; USB/trasporto fisico: archivi e restituzione effettiva sotto supervisione.

## Contratto e invarianti
Loan(loan_id, copy_alias, edition_id, owner_authority, policy_epoch, authorized_return_scope, state); ReturnReceipt(loan_id, copy_alias, receipt_id, receiving_site, condition_state, policy_epoch, signature); OwnerDecision(receipt_id, loan_id, disposition, owner_signature); StockEvent(copy_alias, previous_event, site, inspection_state, authority).
Tenere tre stati indipendenti: custodia fisica (WITH_BORROWER/AT_RETURN_SITE/IN_TRANSIT/AT_OWNER/UNKNOWN), chiusura del prestito (OPEN/RETURN_RECORDED_PENDING_OWNER/CLOSED/DISPUTED), disponibilità per nuovo prestito (NOT_AVAILABLE/AVAILABLE_AT_AUTHORIZED_SITE/UNKNOWN).
La ricevuta rilasciata al deposito è attestazione del sito autorizzato; non promette chiusura finché il titolare non riconcilia la policy nel prototipo. Il proprietario non può negare silenziosamente una ricevuta valida: gestire contestazione esplicita, non sanzioni automatiche. Dopo chiusura, il bene rimane indisponibile finché custodia, ispezione e autorizzazione di rilascio sono verificate. Una restituzione non valida non chiude il prestito di una copia diversa. Eventi duplicati/fuori ordine conservati e riconciliati per ID, epoca, catena causale e autorità; non last-writer-wins. DNA mostra proposte, non assegna beni automaticamente.

## Software subito (non eseguito)
3 biblioteche virtuali, 12 copie fittizie (anche ISBN uguali), 8 prestiti e 16 eventi. Iniettare scansione copia errata, sito non autorizzato, ricevuta persa/duplicata, libro danneggiato, chiusura tardiva, arrivo fisico prima del record, disponibilità vecchia e richiesta concorrente. Confrontare inventario con singolo booleano 'restituito' e macchina a tre stati. PASS: nessuna chiusura della copia sbagliata, nessun nuovo prestito prima del rilascio autorizzato, evidenza di deposito conservata, nessuna perdita silenziosa e convergenza al medesimo stato con identiche prove non conflittuali; conflitti restano espliciti. Metriche: tempo alla riconciliazione, disponibilità non supportate, casi pendenti e byte applicativi.

## Hardware
4–5 schede LoRa, due PC, QR su cartoncini/libri dimostrativi, due punti di deposito e contenitore trasportato da docente. Prima prova con due finestre A→B→C disgiunte; registrare separatamente consegna fisica, attestazione del sito e decisione proprietario; solo dopo valutare trasferimenti fra scuole convenzionate. Rispetto dei limiti radio e nessuna modifica al profilo.

## Privacy/sicurezza
Nessun nominativo, tessera, cronologia di lettura, dato economico o fine reale nei messaggi. Token di prestito a scadenza e mapping locale (inizialmente sintetico), cifratura autenticata dove necessaria, controllo ruoli, anti-replay, nessun trasferimento non supervisionato di beni da parte dei minori. Non inferire responsabilità individuali da una mancata consegna.

## Distinzione e riferimento
UC-042 traccia la custodia fisica, UC-043 fa matching di beni, UC-194 regola la concessione esclusiva, UC-315 verifica idoneità strumenti e UC-338 compone kit. UC-365 riguarda la **restituzione presso terzi disconnessi e la separazione fra deposito, chiusura e disponibilità per un nuovo ciclo**. Riferimento operativo: [Koha, manuale circolazione, Check in messages](https://koha-community.org/manual/24.05/en/html/circulation.html) distingue restituzione in una sede diversa e trasferimento; qui si propone una variante DTN didattica, non un'integrazione Koha già esistente.
