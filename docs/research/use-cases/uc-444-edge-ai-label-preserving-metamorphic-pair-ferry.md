# UC-444 — Edge AI/Romeo: verificare la stabilità del modello con trasformazioni controllate

**Stato (29 dicembre 2026):** proposta documentale, non implementata né valutata. Difficoltà media software, medio-alta con robot. [Indice](INDEX-2026-12-29.md) · [Catalogo](CATALOG.md). PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema e attori
Un classificatore di forme per Romeo riconosce un triangolo in una foto, ma potrebbe cambiare categoria dopo una rotazione dell'immagine. Se il compito è riconoscere la forma indipendentemente dall'orientamento, questo cambiamento è un segnale di fragilità. Non tutte le trasformazioni preservano il significato: ruotare una freccia cambia la direzione; ritagliare un oggetto può eliminare informazioni essenziali.

Laboratori AI a Milazzo, Venetico e Rometta, docente, revisore, PC/Pi e Romeo facoltativo su banco, cache Raiatea, 4–5 board e relay volontari. Oggetti inerti e immagini sintetiche/autorizzate, nessuna immagine di persone.

## PollicinoNet e bearer
Ogni laboratorio riceve la stessa ricetta di test, esegue localmente le coppie originale/trasformato sullo stesso modello e invia conteggi per trasformazione. DISCOVERY per versione del protocollo, round, shard e disponibilità; EXACT per manifest, contatori e identità dei risultati; SEMANTIC per descrizioni. LoRa per richieste e piccoli riepiloghi entro budget, BLE/Wi-Fi per coppie di immagini, Internet opzionale e SSD/SD per modello/dataset. I relay possono portare i report dopo che il laboratorio è offline; non centralizzare immagini per il solo calcolo delle metriche.

## Metodo, esempio e contratto
Il metamorphic testing confronta il comportamento del programma su input legati da una relazione prevista. Iniziare con classificazione deterministica di forme geometriche e rotazioni di 90 gradi esatte su canvas quadrato senza crop, con relazione di etichetta invariata approvata. Congelare modello, preprocessing, dizionario, versione della trasformazione, seed, campioni e protocollo. Le trasformazioni non idonee vanno escluse esplicitamente; non convertire una violazione attesa in errore AI.

Per ogni coppia valida registrare stable (stessa classe) o changed (classe diversa); per i soli campioni con label di riferimento verificata contare anche entrambi corretti, solo originale corretto, solo trasformato corretto, entrambi errati. Stable e corretto sono dimensioni distinte: il modello può sbagliare in modo stabile. Non dedurre stable dalla tabella di correttezza, perché due errori possono avere classi diverse. Contare separatamente coppie escluse, mancanti, astensioni o output non comparabili; dichiarare denominatori. Esempio sintetico: su 20 coppie valide, 18 predizioni uguali e 2 diverse danno stabilità 90%; se 5 delle 18 stabili sono entrambe errate, 90% non è accuracy. Due contatori 32 bit per stabilità = 8 byte teorici per trasformazione, esclusi altri conteggi e overhead.

Manifest per round: hash modello e preprocessing, ID trasformazione e relazione, unità di campionamento, partizione disgiunta, lista/commitment autorizzato di coppie e revisione. Sommare soltanto shard compatibili, deduplicare per ID e sostituire revisioni senza doppio conteggio; per le coppie mancanti usare stato incompleto o limiti [stable/N, (stable+unknown)/N] quando N è noto e tutte le altre coppie sono eleggibili. Nessuna generalizzazione a trasformazioni non provate, nessun confronto automatico di punteggi non calibrati.

## Software (proposto)
24 fixture con classificatori fittizi, coppie stabili ma errate, cambi correttivi e peggiorativi, astensioni, trasformazioni vietate, coppie duplicate, label tardive, shard sovrapposti, revisione e cambio profilo. Oracolo centralizzato sulle coppie ammesse: contatori e denominatori identici; nessuna promozione di stabilità a correttezza; report incompleto o rifiutato per incompatibilità. Preregistrare trasformazioni e criteri prima di un futuro benchmark su holdout. Nessun modello valutato oggi.

## Hardware e sicurezza
4–5 board, PC/Pi, oggetti stampati, camera di banco opzionale e riferimento umano. Le rotazioni digitali non sono evidenza di robustezza a rotazioni fisiche: queste richiedono acquisizioni e prove separate controllando luce e prospettiva. Misurare consegne, byte, ritardi e completezza; non comandare attuatori robotici né utilizzare classificatori come dispositivo di sicurezza. Minimizzare metadati e accesso alle immagini; autenticare manifest e risultati, autorizzare il riuso e conservare le evidenze localmente secondo policy. No volti, biometria o graduatorie personali.

## Distinzione e riferimento
UC-426 confronta due modelli sugli stessi esempi; UC-438 studia astensione; UC-441 misura errori multilabel; UC-387 corregge coordinate geometriche; UC-219 confronta risultati di worker. Qui si prova una relazione attesa tra predizioni dello stesso modello su input correlati, con o senza label, senza confondere stabilità e accuratezza.
Riferimento: [Metamorphic Testing for Convolutional Neural Networks: Relations over Image Classification](https://ieeexplore.ieee.org/abstract/document/9598526), IEEE IRI 2021, DOI 10.1109/IRI51335.2021.00020.
