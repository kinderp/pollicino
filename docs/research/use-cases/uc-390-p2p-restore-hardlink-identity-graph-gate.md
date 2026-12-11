# UC-390 — Backup P2P: stessi byte, identità distinte e ripristino degli hard link

**Stato (11 dicembre 2026):** proposta documentale, non implementata né testata. Difficoltà medio-alta. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema, attori e scenario

Un progetto Linux contiene A e B come hard link: due nomi dello stesso oggetto del filesystem. C è invece un file indipendente, inizialmente con gli stessi byte. La deduplicazione dello storage può conservare il blob una sola volta, ma il ripristino non deve trasformare C in un altro hard link o separare A e B se il profilo promette quella relazione. Una scrittura in A deve riflettersi in B, non in C. Hash identici non significano identità dello stesso oggetto. Attori: sorgente Linux autorizzata, due cache scolastiche, host di ripristino, verificatore e relay volontari. Scenario sintetico: Milazzo crea snapshot, Venetico e Rometta custodiscono oggetti; studenti portano richieste e ricevute durante spostamenti normali.

## Perché PollicinoNet e bearer

DISCOVERY annuncia snapshot e richieste compatte, EXACT trasferisce blob e manifest autenticato, SEMANTIC può descrivere limiti all'operatore. LoRa per coordinate e stati; BLE per manifest piccoli; Wi-Fi/Internet/SSD per payload e alberi. Si può riusare lo stesso contenuto senza fondere identità logiche indipendenti. Non si modifica il contratto EXACT né il PHY.

## Modello minimo e invarianti

Manifest coerente di snapshot con percorsi relativi, tipo, hash pieno e ID logico di gruppo di hard link assegnato durante cattura stabile; inode/device usati solo come evidenza locale nello snapshot, non come ID globali riutilizzabili. Gruppi distinti possono avere lo stesso digest. Preflight destinazione, autorizzazioni e supporto agli hard link nel volume; staging isolato. Scrivere un file indipendente per gruppo, poi creare altri nomi nello stesso gruppo; nessun hard link a blob condiviso della cache o a file fuori staging. Verifica post-ripristino: hash e dimensioni; uguaglianza/diversità della coppia device/inode dove supportata; verifica di modifica su copia usa-e-getta. Se non supportato, stato TARGET_UNSUPPORTED; eventuale copia indipendente solo con approvazione esplicita, senza dichiarare equivalenza strutturale. Link simbolici e altri tipi speciali fuori scope. Per restore parziale dichiarare il sottoalbero richiesto, non pretendere di recuperare nomi esterni non inclusi.

## Software subito (proposta)

12 fixture in directory temporanee: A/B linked e C indipendente con stesso digest; gruppi disgiunti, percorso selettivo, ordine invertito, manifest incompleto, link fuori staging, target senza supporto, interruzione e ripresa. Confrontare materializzazione naïve per digest con manifest di identità; baseline GNU tar con hard link. PASS: nessun merge o split non autorizzato; hash corretti; nessun accesso esterno; nessun TREE_VERIFIED se le relazioni richieste mancano. Misurare byte, spazio temporaneo e tempi locali separatamente. Non sono risultati eseguiti.

## Hardware reale e sicurezza

Il test semantico si può fare su un solo PC Linux senza LoRa, in directory temporanee. Per la prova di rete: 3–4 schede, due PC/Raspberry Pi, volumi autorizzati e cache disconnesse; verificare tempi di recupero, duplicati, byte per bearer e ricevute applicative. Nessuna misura radio è implicata dal test locale. Solo file sintetici, niente path personali; quote di spazio, limiti al numero di link, autenticazione dei manifest, rifiuto traversal/symlink, no-clobber e verifica indipendente. Non cancellare sorgenti sulla sola base di un digest.

## Novità e riferimenti

UC-012 descrive backup generico; UC-162 selezione delle dipendenze; UC-373 collisioni tra percorsi sul target e protezione dai link non autorizzati, ma non rappresentazione positiva delle classi di equivalenza degli hard link; UC-384 regioni zero; UC-385 cattura coerente. Qui si distingue esplicitamente identità di file da identità di contenuto. Riferimento: [GNU tar manual, Hard Links](https://www.gnu.org/software/tar/manual/html_node/hard-links.html), comportamento di archiviazione e opzione di dereferenziazione; [Debian tar manpage](https://manpages.debian.org/buster/tar/tar.1.en.html). Nessuna nuova garanzia applicativa già implementata.
