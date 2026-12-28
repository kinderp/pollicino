# UC-439 — Pluviometri scolastici: calibrazione dipendente dall'intensità di pioggia

**Stato (28 dicembre 2026):** proposta documentale, non implementata né collaudata. Difficoltà media software, medio-alta per la prova metrologica. [Indice](INDEX-2026-12-28.md) · [Catalogo](CATALOG.md). PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema concreto
Un pluviometro a vaschetta basculante emette un impulso per ogni ribaltamento. La quantità effettiva associata a un impulso può dipendere dalla velocità del flusso. Due strumenti con contatori perfettamente consegnati possono quindi fornire misure non confrontabili. Una calibrazione statica non garantisce la stessa accuratezza sotto flusso intenso. Non dedurre intensità dal tempo di arrivo dei pacchetti.

## Attori, scenario e bearer
Docenti di informatica e scienze, tre stazioni di banco ipotetiche a Milazzo, Venetico e Rometta, pluviometro, logger, riferimento di volume/massa, revisore, 4–6 schede e relay volontari. PollicinoNet porta piccoli riepiloghi e riferimenti alla curva di calibrazione anche se stazioni e revisore non sono simultaneamente raggiungibili. LoRa: coordinate e stati/conteggi compatti entro budget; BLE: incontro vicino; Wi-Fi/Internet: curve, log di impulsi e verifiche; SD/USB o trasporto fisico supervisionato. Nessun link intercomunale presunto.

## Modello candidato
- Manifest: strumento, epoca, profilo/versione di calibrazione, area di raccolta, unità, definizione di intervallo e intervallo di validità.
- Finestre disgiunte: durata osservata, conteggio impulsi, stima di intensità da tempo locale valido, qualità, incertezza e riferimento ai dati originali.
- Per un banco sintetico: 100 impulsi nel regime A a 0,20 mm/impulso e 100 nel regime B a 0,22 mm/impulso danno 42 mm anziché 40 mm nominali. Questi coefficienti sono inventati, non una curva utilizzabile.
- Se il modello è tabellare per classi di regime definite a priori, i conteggi per classe permettono di ricostruire la somma nel modello. Non inferire la classe da contatori aggregati quando manca il tempo locale; non estrapolare fuori dominio, non applicare una curva di altro strumento o doppia correzione.
- Registrare UNKNOWN/OUT_OF_PROFILE e durata non osservata. Versioni nuove producono derivati separati senza sovrascrivere i raw. Duplicate/revisioni per identità di finestra: una revisione autorizzata sostituisce la precedente; conflitti in quarantena.

DISCOVERY individua profili/log disponibili, EXACT verifica manifest e riepiloghi canonici completi con identità integrale; SEMANTIC non è prova metrologica.

## Software (proposto)
24 fixture riproducibili: flussi costanti e variabili, classi limite, impulsi duplicati, reset, ritardo, lacune, profili incompatibili, revisioni. Oracolo centralizzato sui dati sintetici con aritmetica razionale o tolleranza prefissata. Accettazione: somma coincidente nel modello, niente doppio conteggio, nessun valore corretto dichiarato valido fuori dominio; misurare byte di payload/manifest/ricevute e richieste di riparazione rispetto al log completo.

## Hardware (successivo)
Banco con acqua pulita, recipiente graduato o bilancia, flusso regolabile supervisionato, logger indipendente e pluviometro non operativo. Isolare elettronica dall'acqua. Ripetere diversi flussi stabili, tenere separati dati di calibrazione e verifica indipendente; misurare volume/tempo, impulsi, residui, incertezza, poi trasportare lo stesso dataset attraverso relay in due incontri disgiunti. Misurare consegne, ritardi, byte e completezza. Nessun rilievo fisico eseguito; non produrre allerte idrogeologiche.

## Privacy e sicurezza
ID di stazioni sperimentali, nessun GPS degli studenti, niente dati personali; autenticazione applicativa, antireplay, controllo revisioni, coordinate pubbliche non sensibili; la firma non certifica la misura. Rispettare autorizzazioni, limiti radio e stop locale.

## Anti-duplicati e riferimento
[UC-302](uc-302-rain-gauge-reboot-counter-epoch-evidence-ferry.md) tratta continuità del contatore; [UC-366](uc-366-school-rain-gauge-blockage-maintenance-window-evidence.md) ostruzione; [UC-031](uc-031-sensor-calibration-provenance-ferry.md) provenienza generale; [UC-144](uc-144-catchment-rise-rate-alert-evidence-ferry.md) evento di crescita. Qui il nuovo quesito è la correzione **dipendente dal regime di flusso** e la sufficienza dei conteggi classificati. Fonte tecnica: [review sui pluviometri basculanti e calibrazione dinamica, 2023](https://pmc.ncbi.nlm.nih.gov/articles/PMC10302425/). Non è una certificazione dello strumento.
