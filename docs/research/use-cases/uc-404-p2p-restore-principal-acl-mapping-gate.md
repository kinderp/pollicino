# UC-404 — Backup P2P: permessi e identità sul sistema di destinazione

**Stato (16 dicembre 2026):** proposta documentale, non implementata o collaudata. Difficoltà medio-alta. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema e scenario Messina
Un progetto Linux è recuperato bit-per-bit in un secondo laboratorio. Sul primo PC l'identificativo numerico 1001 appartiene al ruolo dimostrativo A; sul secondo PC può appartenere al ruolo B. Ripristinare alla cieca proprietà e ACL (liste che indicano chi può leggere, scrivere o eseguire) potrebbe concedere accesso al ruolo sbagliato. Due file identici possono avere permessi differenti. Anche una ACL testualmente identica non dimostra equivalenza delle autorizzazioni effettive.
Attori: sorgente autorizzata a Milazzo, cache a Venetico e Rometta, amministratore del target, revisore e 3–4 relay volontari. Usare esclusivamente file e ruoli fittizi.

## Perché PollicinoNet e bearer
LoRa può trasportare hint opachi di snapshot e stato del piano di restore; BLE piccoli manifest; Wi-Fi/Internet/SSD/trasporto fisico blob, ACL e mapping autorizzati. DISCOVERY non prova identità, EXACT verifica i byte dei blob e del manifest separatamente; SEMANTIC spiega un blocco ma non autorizza. I relay non interpretano né acquisiscono i permessi del contenuto.

## Gate applicativo proposto
Manifest versionato con scope di identità sorgente, ruolo logico, tipo oggetto, proprietario/gruppo, mode, ACL e profilo. Mappatura esplicita approvata verso identità del target, con provenienza e versione; stesso UID/GID o stesso nome non basta. Assenza di mapping, collisioni molti-a-uno non approvate, gruppi ignoti, ACL non supportate, maschera/default ACL non verificate = METADATA_ONLY o BLOCKED, non fallback a permessi più larghi. Confrontare diritti effettivi (inclusi mask, gruppo e attraversamento directory) fra ruolo autorizzato e target; nessun allargamento oltre la policy approvata. Il pilot non tratta privilegi amministrativi, setuid/setgid, file capability, device o ACL di sistemi non POSIX: conservare come metadati inerti senza applicarli. Non eseguire file recuperati.
Materializzare solo in staging nuovo privato con accesso minimo e controllo del target. Nessun cambio a utenti, gruppi o permessi di macchine reali; per prove effettive usare VM isolate e utenti di test. Non esportare il contenuto se il profilo non è verificato. Distinguere EXACT_BYTES, ACL_MAPPING_PENDING, ACCESS_PROFILE_VERIFIED, POLICY_CHANGED_APPROVED (non ripristino identico delle autorizzazioni). La verifica si limita ai ruoli e al profilo testato, non alla sicurezza generale del sistema.
Fonte: Linux acl(5), https://man7.org/linux/man-pages/man5/acl.5.html (mask, identità effettiva e permessi).

## Software subito (proposto)
12 manifest sintetici, due domini di identità virtuali e matrice attesa ruolo×oggetto×operazione: UID coincidenti ma identità diverse, ACL mask, gruppo mancante, default ACL, file con stessi byte e diritti differenti, destinazione non supportata, mapping revocato, retry, crash e staging parziale. Oracle indipendente a matrice esplicita. PASS: nessun diritto in eccesso per i ruoli testati, nessun ACCESS_PROFILE_VERIFIED con mapping incompleto o stato parziale. Contare conflitti e costo dei metadati; non dichiarare vantaggi di compressione senza confronto.

## Hardware, privacy e sicurezza
3–4 schede e due PC Linux o VM; facoltativo Raspberry Pi per cache. Trasferire manifest fittizi in differita e verificare lettura/scrittura con identità demo senza privilegi; misurare byte e latenza separatamente dalla validazione ACL. Cifrare contenuti e metadati sensibili secondo profilo autorizzato, autenticare manifest e mapping, nessun elenco di utenti reali o chiave segreta in log. Proteggere cache e staging; rispettare limiti radio verificati. Nessuna copertura o prestazione fisica dichiarata.

## Distinzione
UC-012/162 trattano recupero e dipendenze; UC-373 nomi incompatibili, UC-390 hard link, UC-396 symlink e confini. Qui il nuovo gate riguarda la corrispondenza delle identità e delle autorizzazioni effettive, non i byte né la topologia dell'albero. UC-357 tratta recuperabilità delle chiavi, non autorizzazioni locali del filesystem. Proposta applicativa, nessun cambio al contratto EXACT.
