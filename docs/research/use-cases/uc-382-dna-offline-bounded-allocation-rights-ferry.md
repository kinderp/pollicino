# UC-382 — DNA: quote di assegnazione offline senza promettere risorse inesistenti

**Stato:** proposta documentale, 9 dicembre 2026. Non implementata né collaudata. Difficoltà medio-alta/alta. Solo materiali didattici fittizi; eventuali esercitazioni di protezione civile EXERCISE_ONLY. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema, attori e scenario messinese

Tre scuole organizzano una giornata di robotica con 30 kit dimostrativi identici, da ritirare successivamente. Durante la disconnessione ognuna vede ancora il totale iniziale e potrebbe prometterne 20. La riconciliazione successiva non può cancellare le promesse già fatte. Si può invece preassegnare il diritto di prenotare 12 kit a Milazzo, 10 a Venetico e 8 a Rometta: ogni sportello può confermare richieste soltanto entro la quota di cui dispone realmente. Se Milazzo esaurisce la propria quota mentre Rometta ha diritti inutilizzati, una nuova prenotazione resta PENDING finché non arriva un trasferimento valido di diritti. È un limite voluto, non un guasto da nascondere.

Attori: docente emittente e magazzino simulato, sportelli/autorità locali con PC, DNA per ricerca delle opportunità, collector, relay volontari degli studenti. I relay non emettono autorizzazioni, trasportano eventi. Nessuna copertura radio diretta fra comuni presunta, nessun servizio di soccorso o prenotazione reale.

## Perché PollicinoNet e possibili bearer

I diritti, le richieste e gli esiti sono molto più piccoli dei cataloghi e possono raggiungere le autorità attraverso contatti disgiunti. La rete non deve fingere di essere un database sincrono. DISCOVERY segnala opportunità e stato indicativo; EXACT conserva il registro autorizzato di concessioni, spese e trasferimenti; SEMANTIC spiega la disponibilità senza autorizzare il prelievo. LoRa: ID opachi di richiesta/trasferimento, stato e piccoli record autenticati se compatibili con i limiti esistenti. BLE: sincronizzazione locale; Wi-Fi/Internet: ledger, manifest e riconciliazione; USB/trasporto fisico: registro e kit separatamente. Una conferma di prenotazione non attesta che il bene sia presente o ritirato.

## Modello applicativo proposto (non contratto corrente)

Caso minimo: una campagna, un tipo di kit, quantità intera N immutabile; una sola autorità persistente per sede, inizialmente q_i con somma q_i = N. Nessun refill, rimborso automatico, scadenza che ricrei diritti o replica scrivente concorrente. Ogni sede registra atomicamente ogni concessione con operation_id idempotente prima di comunicarla, e non può concedere né trasferire più dei propri diritti spendibili. Un trasferimento da A a B è debitato durevolmente da A prima di essere pubblicato; B accredita una sola volta l'evento autenticato dopo controllo di campagna, autorità, sequenza e predecessori. Il diritto in transito non è spendibile da nessuno. Eventi fuori ordine sono pendenti; retry/ACK non ricreano diritti. Se una replica perde lo stato, è ripristinata da backup obsoleto o presenta un fork, bloccare nuove concessioni; nessun recupero automatico dei diritti in transito. Il modello minimo assume autorità cooperative, non compromesse e storage locale con atomicità/durabilità da verificare; le firme non impediscono a un'autorità malevola di equivocare.

Invariante globale dell'oracolo: concessioni valide + diritti spendibili + diritti in transito = N; ogni termine >= 0. I diritti non coincidono con la disponibilità fisica: l'operatore mantiene separati prenotazione, presenza, ritiro e annullamento. Un'eventuale cancellazione richiede un protocollo separato e non fa parte del primo test.

Riferimento: il bounded counter è una famiglia di contatori replicati in cui le operazioni consumano o trasferiscono diritti locali per mantenere un limite numerico; vedere [Inria BCounter](https://concordant.gitlabpages.inria.fr/software/c-crdtlib/c-crdtlib.crdt/-b-counter/index.html), riferimento a Balegas et al., DOI 10.1109/SRDS.2015.32. Non si introduce oggi una libreria CRDT o un nuovo formato wire.

## Software subito (piano)

3 sportelli virtuali, 30 unità fittizie, 48 richieste deterministiche, partizioni, trasferimenti ritardati/duplicati, ACK persi, crash prima/dopo commit e reinvio dello stesso operation_id. Confrontare: cache ingenua del totale (baseline non sicura solo in simulazione), autorità centrale irraggiungibile che rinvia, quote preassegnate senza e con trasferimento. Simulare replay, richiesta negativa/eccessiva, versione diversa, evento fuori ordine, perdita o rollback del registro con blocco conservativo. Oracolo indipendente dei diritti e delle promesse.

PASS attesi: zero concessioni valide oltre 30 in tutti i prefissi dell'esecuzione conforme, nessun doppio accredito, nessun diritto spendibile durante trasferimento, nessuna nuova concessione da stato incerto. Misurare richieste soddisfatte/rinviate, diritti immobilizzati, byte di controllo, tempo di riconciliazione. Riportare esplicitamente indisponibilità locale anche quando restano quote altrove. Se una firma autentica contiene un fork, il test deve evidenziare il limite del modello, non promettere prevenzione bizantina.

## Hardware, privacy e sicurezza

4–6 schede LoRa, 3 PC/cache, gettoni o kit fittizi, due finestre di contatto A→relay e relay→B separate, senza percorsi alternativi nel braccio offline. Misurare consegne applicative, byte, ritardo, restart e reale trasferimento di diritti; confronto con oracolo. Verificare limiti radio locali e autorizzazioni prima dell'uso. Solo ID di campagna, sede autorizzata, operazioni sintetiche, chiavi di prova; nessun nome, percorso, pagamento, scorta reale o dato su beneficiari. Limitare replay, parsing, quota e accesso ai registri. La prova non autorizza un servizio di emergenza.

## Distinzione

[UC-015](uc-015-partition-tolerant-resource-ledger.md) riconcilia ledger e conflitti, [UC-194](uc-194-scarce-asset-tentative-reservation-courier.md) richiede l'autorità del singolo oggetto, [UC-340](uc-340-offline-single-use-school-voucher-redemption.md) assegna il singolo voucher a uno sportello; [UC-369](uc-369-drill-supply-package-unit-conversion-reconciliation.md) conserva unità base e genealogia dei colli. UC-382 isola la distribuzione preventiva e il trasferimento conservativo di diritti fungibili su una quantità globale limitata, per autorizzare localmente più sedi durante partizioni senza assegnare individualmente tutti i kit. [UC-137](uc-137-privacy-preserving-relay-budget-voucher-admission-courier.md) riguarda invece budget di traffico, non concessioni di beni.
