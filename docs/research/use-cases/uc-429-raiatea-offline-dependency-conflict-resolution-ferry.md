# UC-429 — Raiatea/P2P: conflitti fra dipendenze offline

**Stato (24 dicembre 2026):** proposta documentale, non implementata né collaudata. PHY LoRa congelato, MAC, firmware e driver invariati. [Indice](INDEX-2026-12-24.md) · [Catalogo](CATALOG.md).

## Problema e scenario
Due progetti Python distribuiti fra scuole dipendono da librerie diverse. Nel medesimo ambiente, A richiede X versione 1 e B richiede X versione 2; entrambe le versioni possono essere in cache, ma non coesistere nel modello di un singolo ambiente con una versione per nome. La presenza dei file non garantisce installabilità. Una versione alternativa di B potrebbe risolvere il problema. Nomi e vincoli sono fittizi.
Docente, laboratorio di Milazzo, cache scolastiche di Venetico e Rometta, due PC isolati, revisore e 4–5 board degli studenti. Utile per corsi di programmazione, Romeo e ambienti AI offline, con passaggi store-and-forward fra sedi.

## Perché PollicinoNet / bearer
Scambiare prima vincoli, disponibilità e descrittori di ambiente; trasferire soltanto gli artefatti della soluzione scelta e verificata. DISCOVERY per ID e richieste; EXACT per manifest di dipendenza, lock e pacchetti; niente SEMANTIC per vincoli autorevoli. LoRa per richieste e piccoli indici, BLE per manifest, Wi-Fi/Internet/USB per wheel e archivi. Nessun download massivo via LoRa per default.

## Contratto candidato
Modello iniziale finito: pacchetti fittizi, versioni intere, una versione per nome e per ambiente, vincoli AND, dipendenze transitive, target Python/OS/architettura dichiarato, catalogo di revisione esplicita. Solver con backtracking o enumerazione. Distinguere SOLUTION_METADATA (combinazione compatibile nel catalogo), UNSAT_IN_CLOSED_CATALOG (nessuna soluzione nell'universo finito dichiarato completo), UNKNOWN_INCOMPLETE_CATALOG, MISSING_ARTIFACTS e LOCAL_TEST_PASSED. La mancanza di una versione in una cache non prova incompatibilità globale. Se il catalogo è incompleto, una soluzione positiva è possibile con metadati completi per quella chiusura; nessuna conclusione negativa globale. Pin esatti e hash completi per ciascun artefatto autorizzato; verificarli e fare smoke test isolato prima di dichiarare prontezza. Non usare --no-deps o bypass di verifica. Ambienti separati come alternativa da approvare, non fusione automatica.

## Software e criteri
24 fixture sintetiche con vincoli transitivi, alternativa di versione, ciclo, catalogo parziale, piattaforma incompatibile, metadati revisionati, oggetto mancante, duplicati e cache riordinate. Oracolo indipendente per enumerazione di tutte le assegnazioni finite. Nessuna soluzione viola un vincolo; nessun UNSAT globale da catalogo incompleto; nessuna prontezza senza chiusura di artefatti verificati e smoke test. Confrontare byte di metadati e artefatti recuperati con trasferimento ingenuo di tutto il catalogo. Riferimento: https://pip.pypa.io/en/stable/topics/dependency-resolution/ ; la prima versione non pretende di reimplementare pip o le regole PEP complete.

## Hardware, sicurezza, difficoltà
4–5 schede, due PC o Pi, cache Wi-Fi isolata e piccoli pacchetti innocui creati per la lezione; verificare trasferimenti effettivi e installazione/test senza Internet. Licenze e provenienza ammesse, firme/manifest autenticati come requisito da validare, sandbox senza credenziali, nessuna esecuzione di pacchetti sconosciuti. Difficoltà medio-alta, alta per generalizzazione a ecosistemi reali.

## Distinzione
UC-029 recupera chiusura di dipendenze già individuate; UC-229 verifica readiness e smoke test, UC-180 autorizzazione, UC-135 compatibilità di schemi, UC-162 restore selettivo. Qui si risolve un problema precedente alla scelta della chiusura: conflitto fra vincoli di versione e informazione incompleta sullo spazio dei candidati.
