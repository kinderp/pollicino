# UC-385 — Backup P2P: acquisizione coerente di una sorgente che cambia durante la lettura

**Stato:** proposta documentale, 10 dicembre 2026; nessuna implementazione o prova eseguita. Difficoltà medio-alta. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema e scenario messinese

Un laboratorio di Milazzo salva un archivio didattico mentre un programma lo modifica. Un file contiene due record di stato: all'inizio entrambi valgono 1, alla fine entrambi valgono 2. Il lettore legge il primo record prima della modifica e il secondo dopo. Ottiene (1,2), una combinazione che non rappresenta una versione applicativa valida. Può calcolarne SHA-256 e trasferirla senza errori a Venetico: EXACT garantisce quei byte, non la coerenza della cattura.

Attori: applicazione scrivente, acquisitore locale, cache, destinatario, revisore e relay degli studenti. Una seconda cache a Rometta conserva una versione precedente. I nodi mobili consegnano manifest e richieste in incontri distinti; nessun percorso RF fra comuni presunto.

## Perché PollicinoNet e bearer

Un riferimento piccolo a una versione immutabile evita di chiedere nuovamente tutti i dati e permette ai relay di recuperare i soli chunk mancanti senza cambiare sorgente logica. DISCOVERY segnala una cattura candidata; EXACT conserva manifest, chunk e hash completi; SEMANTIC può descrivere lo stato ma non autorizza un ripristino. LoRa: ID di cattura, richieste e stato compatto entro profilo esistente. BLE per manifest piccoli; Wi-Fi/Internet/SSD/trasporto fisico per dati grandi.

## Meccanismo applicativo proposto (non nuovo contratto di rete)

Capture={capture_id, source_scope, capture_method, immutable_view_ref, consistency_scope, source_generation_if_supported, manifest_hash, validation_ref, authority}. Stati distinti: CAPTURING, BYTE_EXACT_CAPTURED, SOURCE_CHANGED, CONSISTENCY_UNKNOWN, APPLICATION_CHECKED, REJECTED. La verifica di hash riguarda la vista acquisita, non dimostra l'esistenza di una versione coerente nella sorgente.

- Usare un export transazionale, una vista immutabile o una pausa concordata delle scritture, quando disponibili. Uno snapshot del filesystem non garantisce da solo coerenza semantica fra applicazioni o volumi.
- Controlli di metadata prima/dopo possono segnalare cambiamenti, ma non costituiscono prova di assenza di scritture concorrenti; non dichiarare coerenza sulla loro sola base.
- Se la sorgente cambia o il metodo non fornisce garanzie adeguate, tenere la cattura separata e non pubblicarla come snapshot applicativo verificato. Conservare il precedente snapshot verificato. Non mescolare chunk fra catture senza verificare il manifest immutabile; riuso di chunk con identità completa identica è lecito.
- Il revisore verifica invarianti dell'applicazione toy prima di approvare; non inferire una garanzia per software arbitrario.

## Software subito

12 fixture con due record e tre file sintetici, scrittore deterministico con barriere tra letture, modifica in-place, sostituzione del file, interruzione, cattura immutabile, duplicati e arrivo tardivo dei manifest. Confrontare lettura ingenua e cattura congelata/export controllato su 3 cache virtuali, stessa sequenza di eventi. Oracolo: stati applicativi committati dichiarati dal generatore, hash attesi e registro delle generazioni. Pass: nessuna combinazione ibrida promossa a APPLICATION_CHECKED, nessun falso EXACT per il target dichiarato, nessuna eliminazione della precedente versione approvata; riportare retry, byte e costo di staging. Il caso con scrittore non cooperativo senza vista immutabile resta UNKNOWN.

## Hardware, privacy e limiti

3–4 schede, due PC o Raspberry Pi, volumi temporanei e SSD opzionale. Prima prova A→B→C con contatti separati, Internet escluso nel braccio offline; verificare ricevute e hash, confrontare byte e tempo end-to-end con copia completa e export diretto. Nessun dato scolastico reale, niente file aperti di utenti; eseguire su directory isolate, limiti di spazio, manifest autenticati, nessuna esecuzione automatica del contenuto. Non rivendicare consistenza di database reali senza contratti specifici. Nessun risultato fisico.

## Distinzione e riferimento

UC-012 tratta backup, UC-104 delta, UC-112 resume fra contatti, UC-126 taglio logico fra sorgenti distribuite, UC-281 recupero del servizio, UC-379 staging sul destinatario, UC-384 regioni sparse. UC-385 isola invece il problema della **cattura locale durante scritture concorrenti, prima della pubblicazione del manifest**. Restic documenta l'uso di snapshot VSS e le euristiche di rilevamento cambi: https://github.com/restic/restic/blob/master/doc/040_backup.rst (analogia, non implementazione PollicinoNet).
