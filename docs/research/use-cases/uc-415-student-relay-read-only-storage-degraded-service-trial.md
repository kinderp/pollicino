# UC-415 — Relay degli studenti: servizio degradato con memoria in sola lettura

**Stato (20 dicembre 2026):** proposta documentale, non implementata né collaudata. Difficoltà media per il simulatore, medio-alta per l'integrazione. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema concreto
Un relay B ha già custodito tre capsule di laboratorio. La memoria persistente resta leggibile ma non permette più scritture, oppure un commit restituisce errore. B è ancora acceso e incontra C. Non è semplicemente una coda piena: può avere spazio libero ma non poter promettere nuova custodia. Spegnere tutto può sprecare l'occasione di recuperare le capsule leggibili; dichiarare tutto operativo può produrre false ricevute e perdita di dati.

## Attori e perché PollicinoNet
A sorgente, B relay volontario, C destinatario o nuova cache autorizzata, docente/collector indipendente. Prima banco fisso a Milazzo, poi checkpoint autorizzati a Venetico e Rometta con trasporto differito da parte degli studenti. Nessuna copertura intercomunale presunta. Lo store-and-forward (conservare e inoltrare quando si incontra un peer) permette di salvare copie già disponibili e di rimandare la presa in carico delle nuove. Separare disponibilità radio, leggibilità, scrivibilità e ricevuta durevole.

## Bearer
LoRa per microcapsule già ammesse, riferimenti e stato di capacità limitato se supportati; BLE/Wi-Fi per recuperare oggetti e log più grandi; Internet opzionale, USB/trasporto fisico gestito per recupero. DISCOVERY può indicare servizio degradato; EXACT verifica bytes e manifest; SEMANTIC non dimostra persistenza. Non assumere che la board esponga diagnostica o che il protocollo corrente implementi la policy.

## Policy candidata (applicativa)
Stati NORMAL, READ_ONLY_VERIFIED, STORAGE_UNKNOWN, RECOVERY_PENDING. In READ_ONLY_VERIFIED vietare nuove promesse di custodia, scritture implicite, cancellazioni e cambi permanenti; permettere solo esportazione limitata di oggetti riletti, hash verificati, con autorizzazione e budget validi, se l'implementazione non richiede una mutazione per inviarli. In STORAGE_UNKNOWN sospendere inoltri non verificabili; indicare responsabilità irrisolta, non cancellazione riuscita. La ricevuta del destinatario viene registrata sul suo storage indipendente; B non può marcare localmente un trasferimento come persistito se non scrive, e la sorgente non libera copie senza evidenza valida. I retry dopo ripartenza devono essere deduplicati per identità di occorrenza. Se non è possibile far avanzare il protocollo senza stato durevole, fermare il servizio e conservare la diagnosi. Prima del ritorno a NORMAL, riconciliare coda, ricevute, validità e identità, verificare lettura e scrittura su record di prova non distruttivo e ripetere controllo di persistenza. Mai aggirare policy o rimontare automaticamente una memoria guasta.

## Prova software proposta
24 fixture deterministiche con storage virtuale: read-only, errore di commit, lettura corrotta, errore fsync, ritorno della scrivibilità, riavvio, duplicato, ACK mancante, scadenza, permesso revocato. Confrontare arresto completo vs export conservativo, stesso carico e budget. Oracolo indipendente dei record duraturi e delle ricevute; nessuna nuova custodia confermata senza commit durevole, zero esportazioni non autorizzate o hash errati, nessuna cancellazione non verificata. Conteggiare oggetti salvati, responsabilità irrisolte, byte e tentativi. Il vantaggio rispetto allo stop non è garantito.

## Hardware e misure successive
3–4 schede, due PC o Raspberry Pi, volume di prova separato e collector. Provare inizialmente con adattatore esistente e fault injection sullo storage host (es. apertura read-only di un database sintetico); non forzare guasti della flash o della radio. Se la board non espone le evidenze necessarie, esito fisico inconcludente. Misurare consegne applicative prima/durante/dopo il degrado, ripetizioni, code, errori di persistenza e byte reali. Nessun risultato radio o di affidabilità estrapolato.

## Privacy e sicurezza
Solo capsule artificiali, pseudonimi per campagna, nessuna posizione degli studenti, log locali minimizzati, manifest autenticati come requisito da validare, limiti di export e accesso. Non tentare riparazioni distruttive o bypass dei permessi; stop locale volontario prioritario.

## Novità rispetto al catalogo
UC-108 tratta pressione e ammissione per capacità; UC-253 persistenza dopo power-cut e budget flash; UC-361 ritardo dovuto a scritture concorrenti; UC-370 disconnessione dell'adapter; UC-109 eliminazione sicura delle repliche. Qui si isola la perdita della capacità di scrittura mentre la lettura può essere ancora verificabile, con servizio degradato ed esplicita riconciliazione. Non implica difetto del codice attuale.

Riferimento tecnico: [SQLite result codes](https://www.sqlite.org/rescode.html) distingue READONLY, IOERR e FULL; utile per il prototipo host, non si assume uso di SQLite nel firmware.

[Catalogo](CATALOG.md) · [Indice 20 dicembre](INDEX-2026-12-20.md).
