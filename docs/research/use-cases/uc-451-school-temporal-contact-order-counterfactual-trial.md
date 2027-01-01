# UC-451 — Rete scolastica: effetto dell'ordine dei contatti a topologia invariata

**Stato (1 gennaio 2027):** proposta documentale, non implementata né collaudata. Difficoltà media software, medio-alta sul campo. PHY LoRa congelato, MAC, firmware e driver invariati. [Indice](INDEX-2027-01-01.md) · [Catalogo](CATALOG.md).

## Problema, attori e scenario Messina
Contare gli incontri non basta per capire se una rete intermittente distribuisce contenuti. Esempio sintetico: A possiede una capsula prima di t1; A→B a t1, B→C a t2 permette la consegna a C. Invertendo le due finestre, C non la riceve entro t2, benché coppie, numero di incontri e capacità siano identici. La domanda è quanto il risultato dipenda dall'ordine, non dal numero di relay.

Attori: sorgente/cache di Milazzo, relay volontario, checkpoint di Spadafora o Venetico, destinatario a Rometta, docente e collector indipendente; ruoli ipotetici, inizialmente tre postazioni nella stessa scuola. Nessuna copertura intercomunale presunta; gli studenti non devono cambiare tragitto o orari per il test.

## Perché PollicinoNet e bearer
Lo store-and-forward rende l'ordine degli incontri decisivo. DISCOVERY per ID della campagna e opportunità; EXACT per capsule, manifest e ricevute verificate; SEMANTIC soltanto per spiegazioni. LoRa per capsule piccole che rispettano il budget e per riferimenti, BLE per diagnostica e scambi locali, Wi-Fi/Internet/USB o trasporto fisico per log e dataset artificiali. Separare tempo di produzione, di disponibilità e di arrivo; la rete non crea contatti inesistenti.

## Contratto minimo e modello
Campaign=(id, contact_profile_hash, workload_hash, initial_placement, deadline, seed, policy_hash, clock_quality). Contact=(role_src, role_dst, slot, capacity_class, eligibility, observed_or_synthetic). Receipt=(campaign, object_id, destination, accepted_at, proof_ref). Iniziare con slot disgiunti, capacità intera di capsule uguali e buffer non limitanti; una capsula disponibile all'inizio dello slot può essere inoltrata e resa disponibile solo al termine. Non concatenare due passaggi nello stesso slot. LoRa reale non è modellato come capacità nota senza misure. Fissare workload, TTL, copie, stato iniziale e policy.

Confrontare sequenza originale sintetica con permutazioni di finestre omogenee: conservare conteggi per coppia direzionale, multinsieme dei tempi, profilo di capacità e vincoli di disponibilità (rifiutare permutazioni irrealizzabili per il modello). Esplicitare ciò che NON è preservato, ad esempio correlazioni temporali; non usare un null model come previsione di mobilità o inferenza causale. Metriche: destinatari raggiungibili, consegne verificate entro scadenza, attesa limitata alla scadenza, costo applicativo e quota di permutazioni ammissibili. Distinguere log incompleti da non consegna. Pubblicare anche assenza di differenza o effetto inverso.

## Software ora
Python, simulatore deterministico e enumeratore indipendente di cammini temporalmente validi per la piccola rete a singola capsula senza contesa. Proporre 24 fixture: catena invertita, finestre simultanee, più destinazioni, scadenze, contatti ripetuti, disponibilità incompatibili, capacità zero, duplicati e lacune. Controllare invarianti del rimescolamento, equivalenza con oracolo nel sottocaso, ripetibilità a seed fisso, nessuna consegna prima di disponibilità, nessuna perdita dedotta da log assente. Per più capsule confrontare policy solo a risorse fissate; non chiamare il risultato un ottimo se non dimostrato.

## Hardware e privacy
3–5 board, host e riferimento temporale; eseguire due sequenze controllate alternate con finestre disgiunte, stesso payload e budget, code isolate e percorso alternativo disabilitato. Registrare accettazioni, byte reali, finestre e fallimenti, nessuna prestazione dichiarata prima del collaudo. Solo ruoli temporanei, consenso, niente GPS, indirizzi di casa, orari individuali o classifiche; log a accesso ristretto e retention breve, pubblicare aggregati e trace sintetiche revisionate. Autenticazione di manifest/ricevute, deduplica ed expiry. Non servizio di emergenza operativo.

## Differenze e riferimento
UC-173 interroga la raggiungibilità di una storia; UC-216 pubblica benchmark sintetici; UC-224 calibra previsioni; UC-430 studia capacità, UC-442 rimuove checkpoint, UC-448 ripartisce capacità. Qui si conserva il grafo aggregato e si modifica l'ordine dei contatti per un confronto controfattuale controllato. Petter Holme, Modern temporal network theory: a colloquium, §5.1.1, https://arxiv.org/abs/1508.01303 (metodo generale, non evidenza PollicinoNet). Nessuna implementazione, test o misura in questo aggiornamento.
