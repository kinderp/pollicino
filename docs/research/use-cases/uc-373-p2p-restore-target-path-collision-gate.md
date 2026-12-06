# UC-373 — Backup P2P: ripristino esatto e collisioni dei nomi sul filesystem di destinazione

**Stato (6 dicembre 2026):** proposta documentale, non implementata/testata. Difficoltà medio-alta. PHY LoRa congelato, MAC, driver e firmware invariati.

## Problema concreto e attori
Un laboratorio Linux salva due file distinti, `Lezione.txt` e `lezione.txt`, con contenuti differenti. Entrambi i blob arrivano integri al laboratorio Windows, ma sul filesystem di destinazione i due nomi potrebbero indicare lo stesso file. Un ripristino ingenuo sovrascrive un documento. Non basta verificare gli hash dei blob: occorre verificare anche la rappresentabilità dell'albero sul filesystem di destinazione. Docente, due cache, host di ripristino, verificatore e relay volontari.

## Perché PollicinoNet e scenario Messina
Milazzo prepara un progetto didattico sintetico; Venetico e Rometta custodiscono parti autorizzate; un host scolastico richiede il ripristino. Le schede degli studenti possono portare richieste e stati tra checkpoint anche senza Internet. DISCOVERY segnala profilo di destinazione e stato di verifica con hint opachi; EXACT conserva manifest, nomi originali e blob verificati; SEMANTIC spiega all'operatore i conflitti. LoRa per stato compatto entro i limiti esistenti, BLE per piccoli manifest autorizzati, Wi-Fi/LAN/Internet/SSD/trasporto fisico per alberi e blob. Nessuna copertura intercomunale presunta.

## Contratto proposto
Manifest immutabile con ID snapshot, percorsi originali, tipo di voce e hash. Profilo della destinazione con semantica effettivamente verificata (non dedotta dal solo nome del sistema operativo), regole su maiuscole, nomi riservati, lunghezza, eventuali equivalenze Unicode, collisioni file/directory. Prima della materializzazione eseguire un preflight su tutte le voci e sui percorsi intermedi. Stati BLOB_VERIFIED, TARGET_CONFLICT, TARGET_UNKNOWN, STAGED, TREE_VERIFIED_FOR_PROFILE, REMAPPED_WITH_APPROVAL. Vietare percorsi assoluti, traversal e link non autorizzati; estrarre in directory nuova isolata con controlli no-clobber e contro race/symlink. Una rinomina approvata con mappa reversibile preserva i byte ma non equivale al ripristino dell'albero originale. Non eliminare la sorgente sulla base di BLOB_VERIFIED; verificare l'intero albero e il manifest dopo la scrittura.

## Software subito (proposto)
Preparare 12 manifest toy con coppie case-sensitive, collisioni fra file e directory dopo normalizzazione, nomi incompatibili, percorso ostile, profilo ignoto, mapping approvato e file già presenti. Confrontare due profili virtuali, poi filesystem temporaneo locale; simulare consegna differita del manifest, duplicati e riavvio a metà staging. PASS: nessuna sovrascrittura silenziosa, nessuna uscita dalla sandbox, nessun TREE_VERIFIED se mancano voci o i nomi non coincidono, mapping distinto dal restore esatto. Metriche: conflitti rilevati, byte ritrasferiti inutilmente, voci verificate, esiti per profilo. Le regole emulate non dimostrano comportamento di un filesystem reale.

## Hardware e privacy
3–4 schede, due PC Linux/Windows o volumi realmente configurati con semantiche differenti, storage di prova, eventuale SSD autorizzato. Misurare il comportamento reale dei nomi e completare il restore dopo due incontri controllati; niente file degli studenti, niente inventari pubblici o metadati dei percorsi privati via LoRa, firme e autorizzazioni da verificare a livello applicativo, quote di parsing. Nessun test di recupero reale eseguito.

## Distinzione e fonte
UC-012/162 trattano recupero dei blob e chiusura delle dipendenze; UC-180 l'ammissione del pacchetto; UC-230 la conformità tra bearer. UC-373 introduce la verifica del namespace di destinazione dopo la ricostruzione esatta dei byte. Microsoft documenta le differenze di case sensitivity e la configurabilità per directory: https://learn.microsoft.com/en-us/windows/wsl/case-sensitivity ; vincoli dei nomi: https://learn.microsoft.com/en-us/windows/win32/fileio/naming-a-file . Non è un'estensione del contratto EXACT di rete: è un gate applicativo distinto.
