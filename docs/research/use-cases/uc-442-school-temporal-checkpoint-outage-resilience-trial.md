# UC-442 — Rete scolastica: resilienza alla perdita temporanea di un checkpoint

**Stato (29 dicembre 2026):** proposta documentale, non implementata né collaudata. Difficoltà media software, medio-alta sul campo. [Indice](INDEX-2026-12-29.md) · [Catalogo](CATALOG.md). PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema, attori e scenario Messina
Una rete con numerosi relay può dipendere da un unico punto di passaggio. Contare le consegne o il numero di contatti non basta per capire quali servizi sopravviverebbero alla chiusura temporanea di un checkpoint (es. un laboratorio non disponibile). La domanda è quali destinatari resterebbero raggiungibili entro una scadenza, non chi sia lo studente più utile.

Sorgente A (laboratorio a Milazzo), checkpoint B/C (ruoli ipotetici a Spadafora/Venetico), destinatari D/E (Rometta e una sede rurale ipotetica), docente, collector, 5–8 schede e relay volontari che conservano dati durante gli spostamenti normali. Iniziare con stanze dello stesso edificio. Nessuna copertura intercomunale presunta.

## Perché PollicinoNet e bearer
Lo store-and-forward consente di ricevere, memorizzare e inoltrare in incontri non simultanei. DISCOVERY per scoprire capsule e finestre di servizio; EXACT per consegne e registri verificati; SEMANTIC per descrizioni non probatorie. LoRa: capsule di prova e identificatori entro budget; BLE/Wi-Fi: trasferimenti e log; Internet opzionale solo come percorso esplicitamente marcato; USB/SD o trasporto fisico per log e capsule con provenienza distinta. Escludere bypass non dichiarati nel trial.

## Modello ed esempio didattico
Fissare un elenco di contatti diretti con tempi strettamente crescenti, messaggio disponibile ad A prima di t1, capacità sufficiente per una capsula, storage disponibile, attesa ammessa, scadenza t4. Esempio interamente sintetico: A→B a t1, B→D a t2, A→C e B→E a t3, C→D a t4. D ed E sono raggiungibili nel modello completo. Sopprimendo B per tutto il run, D resta raggiungibile tramite C, E no. Sopprimendo C, entrambi restano raggiungibili. Quindi la perdita di B riduce la copertura potenziale da 2/2 a 1/2, mentre la perdita di C non la riduce. Non è un risultato fisico né una misura causale della rete reale.

Per ogni checkpoint r calcolare R(G,T) e R(G senza r,T), mantenendo invariati sorgente, destinatari, scadenze e contatti degli altri nodi. R è l'insieme dei destinatari raggiungibili entro T. Il delta è la differenza di cardinalità. Modellare anche blackout parziali: se un nodo va offline, distinguere retention della coda da perdita di storage; il caso base rimuove il nodo per l'intero run. Non rimuovere destinatari dal denominatore. Raggiungibilità per una capsula non equivale a capacità simultanea di consegna di molte capsule (UC-430). Dati incompleti: il grafo dei contatti confermati fornisce un limite inferiore di raggiungibilità potenziale nel modello dichiarato; senza un insieme di contatti possibili giustificato, il massimo resta sconosciuto o banale. Il delta fra due limiti inferiori non è un limite della perdita reale.

## Software (proposto)
24 fixture deterministiche con percorsi alternativi, contatti in ordine inverso, nodi isolati, duplicati, blackout temporanei, scadenze e log incompleti. Confrontare scan temporale di raggiungibilità con enumerazione di percorsi temporali su piccoli grafi. Accettazione: insiemi uguali all'oracolo; togliere un relay dal grafo fisso non aumenta la raggiungibilità; nessun esito fisico dedotto dal modello. Tenere separata una simulazione con code/capacità e politica reale, in cui il traffico potrebbe adattarsi.

## Hardware e sicurezza
5–8 board, due PC, finestre di incontro supervisionate. Alternare run di riferimento e spegnimento autorizzato di un checkpoint di prova, con stessa coorte di capsule, budget, ordine pianificato e log indipendenti. Registrare consegna applicativa, byte effettivi, ritardi, occupazione e contatti mancanti; cambiamenti delle condizioni rendono il confronto inconcludente o richiedono repliche. Non interferire con servizi reali o emergenze. ID di ruolo temporanei, niente GPS, tragitti, nomi, classifiche o penalità per gli studenti. Autenticare registri e ricevute; ricevuta mancante non è perdita certa. Nessun sistema di protezione civile operativo.

## Distinzione e riferimenti
UC-098 registra contributi effettivi, UC-103 propone collocazione di relay, UC-179 limita copie, UC-307 tratta perdita e privacy, UC-430 studia capacità aggregata. Qui si confrontano controfattuali di indisponibilità di checkpoint e insieme fisso di destinatari con scadenza; nessuna affermazione causale dal solo replay.
Riferimenti: [Temporal Network Optimization Subject to Connectivity Constraints](https://link.springer.com/article/10.1007/s00453-018-0478-6); [Calculating reachability in temporal networks](https://petterhol.me/2020/09/17/calculating-reachability-in-temporal-networks/).
