# UC-427 — Protezione civile: percorsi accessibili con evidenza incompleta

**Stato (24 dicembre 2026):** proposta documentale, non implementata né collaudata. PHY LoRa congelato, MAC, firmware e driver invariati. [Indice](INDEX-2026-12-24.md) · [Catalogo](CATALOG.md).

## Problema e scenario
Durante una simulazione scolastica, una mappa contiene percorsi A-B-D e A-C-D. A-B è aperto, B-D è chiuso, A-C è aperto, C-D non è ancora verificato. Non basta conoscere singoli ostacoli: occorre distinguere una connessione dimostrata nel modello da una soltanto possibile. Il grafo è un insieme di punti e collegamenti. Non è un sistema di navigazione per emergenze reali.
Docente coordinatore, due squadre adulte/supervisionate di osservazione, revisore, cache nei checkpoint scolastici autorizzati di Milazzo, Venetico e Rometta, 4–6 board studenti volontari. Prima mappa inventata in aula; poi passaggio di capsule fra sedi tramite contatti successivi, senza presumere collegamenti radio diretti. Nessuno deve spostarsi in zone pericolose.

## Perché PollicinoNet / bearer
Le revisioni delle condizioni di singoli archi sono piccole; le mappe complete e le evidenze possono essere grandi. DISCOVERY per ID della mappa/revisione, richieste e annunci; EXACT per record autenticati e mappe complete verificate. SEMANTIC non è prova di percorribilità. LoRa per capsule entro budget verificato; BLE per schede brevi; Wi-Fi/Internet/USB per mappe e prove. Store-and-forward conserva il messaggio durante le disconnessioni.

## Modello candidato
Fissare revisione del grafo orientato, classe di accessibilità fittizia, insieme di archi, finestra di validità e autorità di revisione. Ogni arco ha OPEN_REVIEWED, CLOSED_REVIEWED o UNKNOWN (mancante, scaduto, conflitto o evidenza insufficiente). Costruire G_min con i soli archi aperti verificati e G_max con aperti e ignoti. Se un cammino esiste in G_min: MODEL_PATH_CONFIRMED; altrimenti se esiste in G_max: MODEL_PATH_POSSIBLE; altrimenti NO_PATH_IN_DECLARED_GRAPH. Quest'ultimo non prova assenza di percorsi nel mondo reale. Se revisione/validità del grafo non è verificabile, MAP_UNKNOWN. Una notizia tardiva non può riattivare una revisione superata; risolvere conflitti mediante revisore, non ultimo arrivo. Tutte le etichette riportano finestra, profilo e mappa; nessuna istruzione operativa o indicazione di evacuazione.

## Software e criteri
24 fixture proposte: grafo orientato, chiusure, archi ignoti, revisioni miste, conflitti, scadenze, repliche, consegne fuori ordine; confrontare con enumerazione indipendente di tutti gli stati degli archi ignoti su grafi piccoli. Nessun cammino confermato senza tutti gli archi revisionati e ammessi. Nessun NO_PATH se esiste una completazione ammessa con cammino. Registrare byte codificati inclusi metadati, risultato, latenza virtuale e richieste di riparazione. Riferimento algoritmico: https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.shortest_paths.generic.has_path.html

## Hardware, privacy, difficoltà
4–6 schede e due PC, mappa di cartoncino, ostacoli simbolici senza bloccare uscite; misurare consegne applicative e tempi, distinguere stato fisico rappresentato e messaggi ricevuti. Nessun dato di disabilità, GPS, volto o percorso personale; identificativi dei checkpoint pubblici o sintetici, autorizzazioni e autenticazione da validare, consenso e ritiro. Difficoltà media software, medio-alta organizzativa. Non sostituisce procedure di sicurezza né autorità di protezione civile.

## Distinzione
UC-049 registra stato dei singoli collegamenti; UC-208 aggiunge caratteristiche di accessibilità, UC-397 lega riferimenti a revisioni cartografiche. Qui la nuova domanda è la raggiungibilità globale sotto stati ignoti, con due grafi e tre esiti espliciti. Complementare, non sostitutivo.
