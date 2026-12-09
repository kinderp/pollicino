# UC-384 — Backup P2P: ricostruire file sparsi senza trasmettere gli zeri

**Stato:** proposta documentale, 9 dicembre 2026; nessuna implementazione/test eseguito. Difficoltà medio-alta. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema e attori

Un file sparse può avere una dimensione logica di 1 GiB ma usare solo una piccola parte dei blocchi del disco. Le aree non allocate (buchi) si leggono come byte zero. Per un disco virtuale didattico o un dataset numerico, copiare l'intero flusso logico può consumare inutilmente tempo, memoria e quota. Anche se la compressione classica riduce gli zeri in transito, un ripristino ingenuo può materializzarli sul disco di destinazione e saturarlo. Un buco noto non equivale a un chunk perso.

Attori: laboratorio sorgente, cache, host di ripristino, verificatore, relay degli studenti. Esempio ipotetico: Milazzo prepara immagini raw di dischi virtuali sintetiche, Rometta ha una cache parziale e Venetico dispone di un host per ricostruzione. I relay trasportano richieste e stati tra contatti disgiunti; nessun collegamento radio fra comuni presunto. Nessuna immagine di sistema reale, credenziali o dati scolastici.

## Perché PollicinoNet e bearer

Trasmettere la ricetta esatta delle regioni note nulle e dei segmenti non nulli può essere più conveniente che inviare il file; non è garantito che batta compressione o deduplicazione classica. DISCOVERY segnala manifest, rappresentazione e capacità del target; EXACT verifica la lunghezza logica e l'hash completo SHA-256 del flusso ricostruito; SEMANTIC descrive la categoria, non prova integrità. LoRa: ID opachi, richieste e stato compatti se compatibili; BLE: piccoli manifest; Wi-Fi/Internet: mappe degli intervalli e chunk; USB/SSD o trasporto fisico: dati e snapshot autorizzati.

## Modello proposto (non nuovo wire contract)

Manifest autenticato = logical_size, logical_sha256, representation_version, ordered_extents[], optional_source_allocation_profile. Extent = offset, length, kind=DATA|KNOWN_ZERO, hash per DATA. La mappa deve coprire esattamente [0,logical_size) senza sovrapposizioni o gap impliciti; offset e somme con aritmetica controllata, limiti su dimensione, numero di regioni e costo di hashing. Non interpretare gap, chunk mancanti, errori di lettura o contenuti sconosciuti come zero. Solo una sorgente affidabile che conosce i byte può dichiarare KNOWN_ZERO. Una regione zero può essere allocata o non allocata: l'identità logica è indipendente dalla disposizione fisica. La sparseness non può essere dedotta dalla sola uguaglianza degli hash.

Sul target nuovo e isolato, se il filesystem supporta realmente file sparsi, impostare dimensione logica e scrivere solo i DATA; controllare eventuali scritture parziali e fsync/commit secondo il profilo. Se il target non supporta la sparseness, scegliere fallback pienamente allocato soltanto dopo ammissione di spazio (UC-379), altrimenti rinviare o usare un altro nodo. Verificare SHA-256 leggendo il flusso logico, inclusi zeri; hashing costa CPU/I/O proporzionali ai byte logici anche quando pochi sono trasmessi. Non pubblicare prima della verifica. Stati MANIFEST_VALID, DATA_PENDING, STAGED, EXACT_VERIFIED, ALLOCATION_PROFILE_VERIFIED, DEFERRED_SPACE, FAILED. Misurare occupazione su filesystem reale separatamente dalla dimensione logica; non pretendere uguale mappa fisica di blocchi su sistemi diversi. Se il requisito è preservare una particolare caratteristica del filesystem, serve una verifica applicativa aggiuntiva.

GNU tar tratta i file sparse riconoscendo le regioni nulle senza archiviare tutti i byte zero; usare GNU tar -S come baseline indipendente (vedi [manuale tar(1)](https://man.archlinux.org/man/core/tar/tar.1.en), opzione --sparse). L'idea è trasferire rappresentazioni e frammenti anche da cache P2P disconnesse, non reinventare tar come codec obbligatorio.

## Software subito (piano)

12 fixture deterministiche di file raw sintetici con dimensione logica limitata (p.es. 1–64 MiB per i test iniziali), zeri all'inizio/in mezzo/alla fine, file denso, DATA mancanti, zero falsamente dichiarato, manifest con overlap/gap, offset fuori limite, fine file errata, cache parziali, duplicati e interruzioni. Verificare SHA-256 contro sorgente indipendente; confrontare raw, compressione classica, GNU tar --sparse se presente, chunk reuse e proposta DATA/KNOWN_ZERO. Misurare manifest + payload + ricevute (TRC simulato), costo di hashing e dimensione logica; su filesystem temporaneo misurare anche allocazione osservata, senza confonderla con misure radio. PASS: zero pubblicazioni EXACT di file incompleti o hash errato; zero creazioni oltre quota; nessuna sostituzione di un chunk mancante con zeri; fallback esplicito, base/snapshot protetti. Nessuna superiorità assunta. Non scrivere su dispositivi a blocchi; vietare mount/esecuzione di immagini ricevute.

## Hardware e privacy

3–4 schede e 2 PC o Raspberry Pi con volumi di prova e quote limitate, SSD opzionale. Riprodurre il trasferimento di manifest su LoRa in due finestre e dei DATA su bearer ricco, misurare byte e tempo end-to-end, verificare digest e spazio allocato sul target. Misurare energia/airtime soltanto con strumentazione idonea; se il filesystem non espone allocazione affidabile, riportare UNKNOWN. Proteggere manifest, firme e chiavi; no inventario pubblico di file privati, limite a regioni, dimensioni, quota, tempo CPU e permessi; dati di prova non personali. L'allocazione compressa/deduplicata del filesystem può rendere meno diretta l'interpretazione dello spazio e va annotata.

## Distinzione

[UC-012](uc-012-opportunistic-backup-restore.md) backup generico; [UC-104](uc-104-exact-version-delta-artifact-ferry.md) delta da base; [UC-130](uc-130-cross-artifact-content-defined-chunk-deduplication-ferry.md) riuso dei chunk; [UC-373](uc-373-p2p-restore-target-path-collision-gate.md) collisioni dei nomi; [UC-379](uc-379-reconstruction-peak-storage-admission-gate.md) picco di spazio. UC-384 studia specificamente la rappresentazione esplicita di regioni zero, la distinzione tra byte logici e allocazione fisica e il costo di ricostruzione su target con supporto sparse differente.
