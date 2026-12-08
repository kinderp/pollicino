# UC-380 — IoT scolastico: riscaldamento dell'elettronica e misura ambientale

**Stato:** proposta documentale, 8 dicembre 2026. Nessuna misura. Difficoltà media.

## Problema e attori
Un logger di temperatura e umidità è montato vicino al microcontrollore. Quando il dispositivo lavora, il sensore potrebbe misurare il calore della scheda e non quello dell'aria. Una variazione apparente non deve essere attribuita automaticamente al meteo. Docenti, sensore in prova, riferimento indipendente, logger, collector e relay scolastici. Confronto in laboratorio a Milazzo, poi repliche presso postazioni scolastiche autorizzate a Venetico e Rometta; relay volontari portano i risultati in differita senza geolocalizzazione personale.

## Perché PollicinoNet e bearer
LoRa può trasportare piccoli riepiloghi di differenze, profilo operativo e qualità; BLE per diagnostica locale, Wi-Fi/Internet/USB/trasporto fisico per serie complete, configurazioni e riferimento. DISCOVERY annuncia la disponibilità della prova; EXACT lega dati e profili alle identità/versioni complete; SEMANTIC descrive sospetto di autoriscaldamento senza dichiararlo misurato. Il PHY congelato resta invariato; nessun aumento del traffico radio per provocare calore.

## Disegno proposto
Misure appaiate con ambiente stabile e riferimento caratterizzato indipendente; confrontare un logger a normale carico e a normale carico di elaborazione locale più elevato, entro specifiche. Tenere costanti frequenza di campionamento, ventilazione, alimentazione, distanza e montaggio; controbilanciare ordine A/B e B/A, attendere stabilizzazione, prevedere recupero. Eventuale seconda fase confronta sensore distanziato dall'elettronica, senza cambiare insieme il carico. Registrare run_id, profilo, sensore e montaggio, versione firmware/config, temperatura e RH grezze, riferimento, tempi locali, incertezza, lacune e stato di stabilizzazione. I ritardi di ricezione non definiscono la finestra fisica. Se riferimento varia, intervalli incompatibili o effetto sotto incertezza: INCONCLUSIVE. Conservare dati originali; nessuna correzione universale o compensazione RH automatica.

## Software immediato
24 coppie sintetiche, bias dipendente dal carico, deriva ambientale comune, warm-up, lacune e consegna fuori ordine. Verificare che differenze appaiate siano riferite allo stesso intervallo/profilo e che revisione tardiva possa invalidare una conclusione. Accettazione: zero attribuzioni certe da riferimento mancante o confronto non valido; recupero della differenza artificiale entro tolleranza predefinita per fixture valide. Non è un modello termico validato.

## Hardware, privacy e sicurezza
3–4 schede, due sensori T/RH compatibili, riferimento indipendente, due PC e alimentazione ordinaria idonea. Misurare differenze e ripetibilità; non riscaldare intenzionalmente batterie, non superare specifiche, niente contenitori chiusi non idonei. Solo postazioni didattiche, nessun dato domestico o inferenza di presenza personale. Manifest autenticati, log minimizzati. Nessun uso meteo/sanitario operativo.

## Originalità e fonti
UC-031 tratta calibrazione, UC-074 frequenza di campionamento, UC-223 microclima sole/ombra, UC-334 disponibilità radio al variare delle condizioni termiche, UC-362 risposta dinamica a uno stimolo esterno. Qui la variabile è il calore interno al sistema di misura a parità di ambiente, con riferimento indipendente. [Sensirion Design Guide, sezione 3.1, p. 10](https://sensirion.com/media/documents/FC5BED84/662A065D/Sensirion_Temperature_Sensors_Design_Guide_V1.pdf). [Catalogo](CATALOG.md).
