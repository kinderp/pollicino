# UC-389 — Orti scolastici: durata della bagnatura fogliare con esposizione e soglia verificabili

**Stato (11 dicembre 2026):** proposta documentale, non implementata né testata. Difficoltà media–medio-alta. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema, attori e scenario

Dopo rugiada, pioggia o irrigazione due sensori di bagnatura possono indicare tempi differenti: contano posizione, orientamento, soglia e manutenzione. Il sensore è un indicatore locale, non una misura certa di ogni foglia. Due orti scolastici autorizzati a Milazzo e in area Rometta/Peloritani possono confrontare piastre dimostrative con protocolli dichiarati; docenti, logger, sensori, osservatore di riferimento, collector e relay volontari. Non si presume copertura radio fra sedi.

## Perché PollicinoNet e bearer

Trasportare un riepilogo di intervallo e il riferimento alla serie, non tutti i campioni sulla radio. LoRa per coordinate DISCOVERY, versione della soglia e piccoli riepiloghi; BLE per configurazioni/letture vicine; Wi-Fi/Internet/USB per serie esatte e immagini non personali delle sole piastre. EXACT protegge identità e integrità del dato acquisito, non prova la bagnatura fisica. Le schede degli studenti possono portare i riepiloghi in differita.

## Modello minimo

Record di sensore/epoca, orientamento ed esposizione, superficie osservata, metodo, soglia/versione, intervallo di campionamento, stato di qualità e riferimenti indipendenti. Conservare il segnale originale, non soltanto lo stato binario; una revisione della soglia genera una nuova elaborazione con provenienza. In una finestra di 60 minuti, 25 minuti classificati bagnati, 20 asciutti e 15 senza copertura valida: la durata compatibile con il modello di campionamento è 25–40 minuti, non 25 minuti certi di bagnatura fisica. Dichiarare la convenzione di attribuzione delle finestre e l'incertezza tra campioni; non interpolare arbitrariamente. Due sensori con esposizione incompatibile non si aggregano senza protocollo di confronto.

## Software subito (proposta)

24 serie sintetiche con due esposizioni, soglie alternative predefinite, rumore vicino alla soglia, campioni mancanti e revisioni arrivate fuori ordine. Confrontare con un oracolo discreto e con un classificatore che tratta i mancanti come asciutti. PASS: nessuna lacuna trasformata in asciutto; nessun riepilogo approvato privo di profilo; nessuna revisione distruttiva; intervalli coerenti con l'oracolo secondo la convenzione dichiarata. Metriche: copertura, sensibilità del riepilogo a soglia, byte per finestra. Non sono misure di campo.

## Hardware reale

3–4 schede, due sensori di bagnatura commerciali o dimostrativi a bassissima tensione, logger, piastra inerte, osservazione indipendente supervisionata. Separare acqua da elettronica e batterie; nessuna prova con sostanze o su impianti non autorizzati. Prima confrontare piastre nella stessa postazione e alternare posizione/orientamento; poi provare trasporto differito tra scuole. Misurare letture, ritardi di transizione, discordanza e consegna applicativa reale. Non inferire rischio fitopatologico né consigliare trattamenti: servono modello specifico, validazione e competenza agronomica.

## Privacy, sicurezza e riferimenti

Dati di sole postazioni autorizzate con identificativi di campagna, nessuna posizione domestica o traiettoria individuale; autenticazione dei report, integrità delle serie, limiti di richiesta, conservazione minima. Riferimento tecnico: [University of Florida IFAS, How to Avoid Common Problems with Leaf Wetness Sensor Installation and Maintenance](https://ask.ifas.ufl.edu/publication/AE538), consultato 11 dicembre 2026: descrive importanza di installazione, soglie, manutenzione e durata di bagnatura; non valida il nostro hardware.

## Novità

UC-378 stima condizioni compatibili con condensa da aria e superficie; qui si osserva il segnale di una superficie sensibile, con esposizione e soglia confrontabili. UC-341 fornisce il principio di durata con lacune per eventi ON/OFF di una pompa: qui la classificazione deriva da campioni analogici e necessita di profilo e analisi di sensibilità. UC-234/317 riguardano osservazioni dell'orto/umidità delle lettiere; la bagnatura superficiale non è contenuto idrico della biomassa.
