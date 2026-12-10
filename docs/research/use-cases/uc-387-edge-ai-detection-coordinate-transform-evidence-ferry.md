# UC-387 — Edge AI/Romeo: riportare le coordinate dei rilevamenti all'immagine originale

**Stato:** proposta documentale, 10 dicembre 2026. Nessun modello valutato, nessun test o rilievo fisico. Difficoltà media software, medio-alta con robot. PHY LoRa congelato, MAC, driver e firmware invariati.

## Problema e scenario

Un laboratorio prepara un riconoscitore di componenti per Romeo o per una postazione maker. Un'immagine originale di 1280×720 viene ridotta a 640×360 e centrata in un quadrato 640×640 mediante 140 pixel di bordo sopra e sotto (letterbox). Il modello indica un rettangolo con angoli (100,190) e (200,290) nello spazio del quadrato. Se il ricevente moltiplica tutte le coordinate per 2, ottiene y=380..580 anziché y=100..300. La categoria potrebbe essere corretta, ma l'annotazione cade sull'oggetto sbagliato. Numeri teorici, non inferenza reale.

Attori: nodo camera/edge, laboratorio AI a Milazzo, revisore a Venetico, cache Raiatea, eventuale Romeo su banco, relay degli studenti in incontri distinti a Rometta.

## Perché PollicinoNet e bearer

Le coordinate, il profilo geometrico e l'identità dell'immagine sono molto più piccoli dell'immagine stessa. LoRa può segnalare un rilevamento candidato e l'ID del manifest; BLE trasferisce piccoli manifest, Wi-Fi/Internet/SSD e trasporto fisico recuperano immagini e modelli autorizzati. DISCOVERY non prova identità, EXACT lega input originale e derivato, trasformazione e predizione; SEMANTIC è una descrizione o stima, non misura fisica né comando di movimento.

## Meccanismo applicativo proposto

Detection={id,source_hash,source_shape,derived_hash,model_hash,transform_hash,coordinate_frame,box_format,box_values,class_id,confidence,revision}. Transform={source_shape,derived_shape,scale_x,scale_y,pad_left,pad_top,crop_if_any,rounding_rule,orientation,profile}. Per il prototipo limitarsi a resize e padding con scale positive, coordinate continue xyxy riferite agli spigoli pixel e orientamento noto; crop/rotazioni e altri formati restano non supportati fino a verifica specifica. Dati normalizzati richiedono dimensioni e frame espliciti.

Formula didattica: x_original=(x_model-pad_left)/scale_x; y_original=(y_model-pad_top)/scale_y. Registrare padding effettivo e scale reali, non inferirli dalla sola risoluzione nominale. Esempio: (100,190,200,290) → (200,100,400,300). Non correggere due volte un output già in coordinate originali. Se un box cade interamente nel padding, rifiutarlo; se attraversa il bordo, segnalare clipping esplicito, non inventare area osservata. Stati: FRAME_UNKNOWN, TRANSFORM_MISSING, INVALID, PROJECTED_CANDIDATE, HUMAN_REVIEWED. La proiezione geometrica valida non prova il riconoscimento semantico, la distanza o la posizione nel mondo.

## Software subito

24 immagini geometriche generate deterministicamente, tre aspect ratio, padding simmetrico e asimmetrico, scale con arrotondamento, 4 manifest mancanti, formato ignoto, hash diverso, box nel padding, clipping, doppia trasformazione e arrivo tardivo. Generare box oracle in originale e proiettarli avanti/inverso; confrontare baseline ingenua che usa solo le dimensioni con trasformazione dichiarata. Pass: errore geometrico massimo ≤1 pixel nelle fixture non ambigue con arrotondamento dichiarato; zero box promossi se manifest/frame non verificato; nessuna modifica dell'originale; conservare box candidato e revisione. Riportare errori, byte dei manifest e tempi; non è un benchmark del modello.

## Hardware, privacy e limiti

3–4 schede, 2 PC o Raspberry Pi, camera e forme/oggetti inerti su banco; Romeo opzionale, fermo o con controllo e arresto esclusivamente locali. Ripetere la cattura e la verifica indipendente su due host; misurare consegna applicativa, byte, ritardo e sovrapposizione con annotazione umana. Nessun volto, targa, luogo privato o immagine di studenti; hash e autorizzazioni non pubblici, quote e parser bounded. Niente droni necessari, niente comando motorio via LoRa e nessuna deduzione metrica da coordinate pixel.

## Distinzione e riferimenti

UC-060 trasporta evidenze fotografiche, UC-127 riproduce inferenze, UC-150 mosaici, UC-332 scala metrica e crop/resize in microscopia, UC-363 metriche di classificazione, UC-381 separazione dei gruppi fisici. UC-387 isola **l'inversione del letterbox e l'identità del sistema di coordinate dei box di object detection**, senza promuovere coordinate a misure fisiche. Ultralytics documenta scale_boxes e padding: https://docs.ultralytics.com/reference/utils/ops/ e https://docs.ultralytics.com/reference/data/augment/ . Non implica dipendenze o adozione del framework.
