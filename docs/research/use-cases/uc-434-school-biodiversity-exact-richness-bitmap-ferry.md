# UC-434 — Biodiversità scolastica: ricchezza osservata da bitmap ricomponibili

**Stato (26 dicembre 2026):** proposta documentale, non implementata né collaudata. Difficoltà media; medio-alta per revisione tassonomica. PHY LoRa congelato, MAC, firmware e driver invariati. [Indice](INDEX-2026-12-26.md) · [Catalogo](CATALOG.md).

## Problema e scenario Messina
Due gruppi scolastici osservano rispettivamente {A,B,C} e {B,C,D}. Sommare 3+3 produce 6, mentre le specie distinte confermate sono 4. Si vuole calcolare ricchezza osservata e sovrapposizione fra sedi senza inviare ogni fotografia. Non equivale a stimare la biodiversità reale, l'abbondanza o l'assenza biologica.
Docente di scienze, gruppi autorizzati in cortili scolastici a Milazzo e Rometta, eventuale terza sede a Venetico, revisore, collector e 3–5 board. Iniziare con carte illustrate fittizie o foto pubbliche autorizzate; successivamente eventuali osservazioni innocue nei cortili, senza raccogliere organismi o divulgare località di specie sensibili.

## Perché PollicinoNet e bearer
Un dizionario congelato di 256 taxa didattici associa ciascuno a un bit. Un bit a 1 indica almeno un'osservazione confermata nel perimetro concordato. Una bitmap occupa 32 byte numerici, esclusi tutti i metadati e overhead. Il relay può trasportare bitmap in incontri successivi; il collector usa OR per unione e AND per intersezione, conteggio dei bit a 1 per ricchezza. LoRa: coordinate DISCOVERY e piccole capsule EXACT entro budget; BLE per bitmap e manifest; Wi-Fi/Internet/USB/SD per immagini, evidenze e dizionari. SEMANTIC per descrizioni non autorevoli. Il relay non deve vedere dati riservati: aggregazione al collector autorizzato nel profilo iniziale.

## Meccanismo candidato
Manifest con campagna, sede/coorte, protocollo, sforzo, hash del dizionario ordinato e versione tassonomica, revisione, stato di completezza, bitmap e riferimenti alle evidenze. Osservazioni candidate AI o non risolte restano fuori dalla bitmap confermata e sono conteggiate a parte. Taxa fuori dizionario devono essere segnalati, mai scartati silenziosamente. Non confrontare bitmap con mapping diverso; revisionare esplicitamente le osservazioni, non reinterpretare i bit. Per revisioni che rimuovono una specie, conservare snapshot per sede e ricomputare OR: un OR cumulativo non consente cancellazioni. Non sommare contributi duplicati. Con siti mancanti il conteggio è limite inferiore nel perimetro noto; nessuna affermazione di assenza per bit a zero. Intersezione solo di osservazioni confermate; comparazioni ecologiche richiedono sforzo/metodo comparabili.

## Prove software proposte
24 scenari di liste artificiali, sovrapposizione, duplicati, revisioni che rimuovono un taxon, siti ignoti, mapping permutato, taxa fuori dizionario. Oracolo con set Python; confrontare unione e intersezione, costo bitmap versus lista sparsa e full evidence, anche con popolazione sparsa. Successo: ricchezza confermata e overlap identici al calcolo sui set ammessi; mai unione fra mapping incompatibili.

## Hardware e misure necessarie
3–5 schede, due o tre PC, carte fittizie o fotocamera facoltativa, riferimento manuale del docente. Provare recupero differito, revisione, payload reale e ritardi. Nessuna presunzione di copertura intercomunale o accuratezza di classificazione AI.

## Privacy, sicurezza e difficoltà
Aggregati per checkpoint, niente GPS preciso, foto di persone o habitat sensibili, revisione umana e autorizzazione di dati/licenze, manifest autenticati da validare. Difficoltà media per bitmap e rete, maggiore per tassonomia sul campo.

## Distinzione e riferimenti
Specializzazione concreta di [UC-035](uc-035-federated-sketch-aggregate-courier.md), che include stime di cardinalità: qui si chiede esattezza dell'unione per universo tassonomico finito, intersezione osservata e gestione delle correzioni non monotone. [UC-116](uc-116-citizen-science-observation-verification-courier.md) tratta revisione della singola osservazione; [UC-185](uc-185-survey-effort-and-negative-observation-courier.md) distingue non rilevato e non osservato; [UC-314](uc-314-coastal-photoquadrat-biodiversity-effort-reviewed-ferry.md) tratta protocollo e copertura visibile; [UC-152](uc-152-privacy-aware-cache-inventory-set-reconciliation-courier.md) riconcilia inventari di contenuti. Riferimento tassonomico: https://techdocs.gbif.org/en/data-processing/taxonomy-interpretation (mapping fra tassonomie, non garanzia di identificazione locale). Nessun test eseguito.
