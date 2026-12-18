# UC-411 — Backup P2P/Raiatea: precisione dei timestamp e sincronizzazione dopo il ripristino

**Stato (18 dicembre 2026):** proposta documentale, non implementata né testata. Difficoltà media-alta. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema concreto e attori
Una scuola ripristina file di un progetto su un supporto con granularità temporale più grossolana. Due versioni diverse dello stesso file possono avere la stessa dimensione e lo stesso mtime (data di modifica) dopo arrotondamento; uno scanner ingenuo potrebbe non richiedere l'aggiornamento. Al contrario la sola differenza di mtime può causare ritrasmissioni di byte già disponibili. Un restore può preservare perfettamente i byte ma non la precisione temporale richiesta.
Attori: sorgente Linux autorizzata, cache scolastiche, host destinatario, revisore e 3–4 relay. Milazzo genera progetti fittizi, Venetico conserva blob e Rometta ospita un host con profilo temporale differente, eventualmente un supporto USB. Gli studenti consegnano manifest e richieste in finestre disgiunte, senza presumere radio diretta fra comuni.

## Perché PollicinoNet e bearer
Scoprire e riusare i byte già presenti, distinguendo versione da data locale, risparmia richieste ingiustificate. DISCOVERY per snapshot e hint di aggiornamento; EXACT per hash completo, manifest e blob verificati; SEMANTIC per spiegare il degrado dei metadati. LoRa per ID, richieste e esiti compatti compatibili con profilo esistente; BLE per piccoli manifest; Wi-Fi/Internet/SSD/USB per file. La verifica del filesystem avviene sull'host.

## Gate applicativo proposto
Manifest immutabile con snapshot_id, path autorizzato, content_hash, size, versione logica del publisher, mtime_ns intero UTC, semantica/precisione dichiarata dalla sorgente e profilo richiesto. Non confondere mtime con ctime o birthtime. L'host misura con scritture di prova in area isolata la precisione osservata del filesystem e la verifica dopo restore con stat; non presume capacità dal solo nome OS. L'uso di una tolleranza deve essere esplicitamente autorizzato dal profilo e non modifica il manifest originale.
Stati distinti: BYTES_VERIFIED / BYTES_MISSING_OR_WRONG; TIME_EXACT / TIME_LOSSY / TIME_UNSUPPORTED / TIME_UNKNOWN; SYNC_CANDIDATE / SYNC_VERIFIED. Uguale size e mtime sono solo hint, mai prova di identità; anche mtime diverso non prova contenuto diverso. Per confermare la sincronizzazione verificare il contenuto della versione attesa con hash completo, salvo evidenza persistente di un oggetto immutabile già verificato e protetto da modifiche. Un aggiornamento concorrente rende la verifica precedente non valida: usare snapshot coerente o rilettura protetta. La versione logica non viene dedotta dall'orologio. Se il profilo impone mtime esatto e il target lo perde, non dichiarare restore completo; consentire un profilo degradato esplicito solo con approvazione. Nessuna modifica delle date per occultare eventi; solo file sintetici.
Esempio didattico: V1 e V2 sono due file di 4 byte, mtime originari a 100 ms e 900 ms dopo lo stesso secondo; con un target simulato che tronca al secondo risultano uguali per size e mtime, ma gli hash completi differiscono.

## Software (proposta, non eseguito)
12 fixture sintetiche e tre cache con profili temporali emulati (1 ns, 1 s, 2 s), rounding dichiarato, stessa size/mtime ma contenuto diverso, stesso contenuto con mtime diverso, file modificato durante verifica, clock non monotono, versioni tardive, riavvio. Oracolo su bytes, versione e metadati attesi; zero falsi SYNC_VERIFIED, zero TIME_EXACT non confermati da readback, nessuna regressione su revisione già superata. Baseline scanner size+mtime vs scanner con hash e cache immutabile: misurare letture disco, CPU, richieste, byte totali e falsi skip. Prova locale con Python os.utime(ns=...), os.stat e hashlib, senza radio.

## Hardware, sicurezza
3–4 schede, due PC/VM, un filesystem o supporto di prova con granularità verificata; misurare precisione effettiva e latenza di aggiornamento/richieste relay. Non usare dati o backup reali; directory temporanee senza privilegi, manifest autenticati, validazione dei percorsi e delle quote; non importare metadati o percorsi privati. Timestamp possono rivelare abitudini: solo dati artificiali. Nessuna pretesa di conservazione forense.

## Distinzione e fonte
UC-104 seleziona la base esatta del delta; UC-373 gestisce collisioni dei nomi; UC-385 cattura sorgenti attive; UC-390/396 preservano link e UC-404 identità/ACL. Questo caso isola granularità del tempo di modifica e falsi skip nella sincronizzazione post-restore. Documentazione Python 3.14: os.stat e os.utime, https://docs.python.org/3.14/library/os.html#os.utime (precisione dipendente dal filesystem).
