# UC-416 — DNA: riuso degli sfridi e piani di taglio distribuiti offline

**Stato (20 dicembre 2026):** proposta documentale, non implementata né collaudata. Difficoltà media–medio-alta. Nessuna modifica al PHY LoRa congelato, MAC, firmware o driver.

## Problema e scenario
Tre laboratori devono produrre piccoli supporti didattici in cartoncino o listelli non strutturali. Hanno avanzi di lunghezze diverse. La somma dei centimetri disponibili non prova che sia possibile ricavare i pezzi necessari: due ritagli da 50 cm non producono un pezzo intero da 60 cm. Anche un avanzo da 100 cm non può produrre due pezzi da 50 cm se ogni taglio consuma materiale. Con DNA si cercano combinazioni fisicamente compatibili, non soltanto quantità totali.

## Attori, PollicinoNet e scenario Messina
Laboratori donatori, richiedenti, docente custode, operatore autorizzato, DNA/DNATrace per bisogni e provenienza, Raiatea per disegni/versioni, relay volontari. Milazzo pubblica un bisogno, Venetico e Rometta piccoli inventari di avanzi; i nodi degli studenti trasportano aggiornamenti durante i normali spostamenti, senza tracciare percorsi. Nessuna copertura diretta presunta. LoRa per riferimenti, disponibilità e revisioni; BLE/Wi-Fi per manifest, foto prive di persone e piani; Internet opzionale; trasporto fisico dei pezzi solo gestito dai responsabili. DISCOVERY segnala candidati; EXACT lega la revisione del piano e l'inventario; SEMANTIC non certifica misure o compatibilità.

## Modello semplice e regole
StockPiece(piece_id, revision, owner, material_profile, usable_length_mm_lower_bound, width_thickness_profile, condition, evidence_hash, status, expiry).
Need(need_id, revision, required_lengths_mm, material_profile, tolerance_profile).
Plan(plan_id, stock_revision_refs, need_revision_refs, assignments, kerf_mm, trim_allowance_mm, cut_count_policy, owner_approval).
Primo modello unidimensionale con pezzi della stessa sezione, senza giunzioni. Usare misure intere conservative, spessore di taglio e numero di tagli dichiarati (es. due pezzi con un taglio di separazione, con rifilatura o residuo da separare conteggiare anche i tagli ulteriori). Verificare su ogni singolo avanzo: somma lunghezze + perdite + margini <= lunghezza utilizzabile; considerare difetti o escludere pezzi incerti. Il solver produce CANDIDATE, non una conferma. Solo l'autorità del pezzo può riservare una revisione ed evitare promesse simultanee incompatibili. Dopo taglio supervisionato, l'avanzo originario è consumato e si registrano nuovi pezzi fisici misurati (o stato UNKNOWN), con lineage e ricevuta. La cancellazione di un piano non ricrea materiale già tagliato. Non confermare un piano multisede senza tutte le approvazioni necessarie.

## Software
18 inventari sintetici con lunghezze frazionate, margini, diverse sezioni, duplicati e revisioni stale, prenotazioni concorrenti, taglio parziale e residui ignoti. Enumerazione esaustiva per casi piccoli come oracolo; confrontare first-fit e ricerca esatta o solver a vincoli senza presumere ottimalità. PASS: nessun piano dichiarato fattibile viola i vincoli fisici dichiarati; nessuna doppia riserva/consumo; nessun residuo pubblicato come disponibile senza evidenza. Misurare richieste soddisfatte, scarto previsto, costo di calcolo, byte con metadati e piani non confermati. Nessuna stima di risparmio reale senza prova.

## Hardware
4–6 schede, 2–3 PC, righello e strisce di carta/cartoncino già preparate; utilizzare simboli di taglio o separazioni manuali di materiale innocuo con docente. Nessun utensile motorizzato necessario, nessun comando automatico a macchine o uso strutturale. Verificare lunghezze e residui effettivi indipendentemente dal piano. Trasferire inventari sintetici fra checkpoint; misurare ritardo di riconciliazione e conflitti, byte e scarto fisico solo se misurato.

## Privacy e sicurezza
ID dei materiali, non degli studenti; nessun dato di acquisto personale o pagamenti. Solo beni scolastici autorizzati, manifest autenticati, inventario con accesso per ruolo, scadenze, ricevute idempotenti. Niente segreti commerciali, componenti pericolosi, sostituzioni di materiali critici o decisioni di fabbricazione automatica.

## Novità
UC-043 è il mercato del riuso; UC-047 trasporta lavori di fabbricazione; UC-293 verifica compatibilità di ricambi; UC-344 distingue bene intero e recupero parti; UC-392 confronta quantità e prezzi. Qui il vincolo è la **fattibilità geometrica per singolo pezzo e la perdita di materiale**, con inventario fisico che cambia irreversibilmente. Applicabile anche a laboratori maker, cartolerie, falegnamerie aderenti e cooperative, previa validazione.

Riferimento: [OR-Tools: bin packing](https://developers.google.com/optimization/pack/bin_packing) per la logica di assegnazione a capacità; il modello proposto aggiunge stock eterogeneo, perdite e vincoli di revisione.

[Catalogo](CATALOG.md) · [Indice 20 dicembre](INDEX-2026-12-20.md).
