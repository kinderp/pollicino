# UC-409 — DNA/Raiatea: ingredienti e sostituzioni di un menù offline

**Stato (18 dicembre 2026):** proposta documentale, non implementata né collaudata. Difficoltà medio-alta. Solo esercitazione con schede e ricette fittizie, nessun servizio alimentare reale. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema concreto e attori
In una fiera scolastica simulata, un espositore pubblica una scheda ingrediente V1 per il prodotto dimostrativo P. Prima dell'apertura sostituisce un ingrediente: V2 cambia la dichiarazione. Un pannello scolastico offline conserva V1 e un relay tardivo potrebbe farla riapparire. Il nome commerciale non identifica la ricetta effettiva, e una ricetta priva di una dichiarazione non dimostra l'assenza di un allergene. La domanda è come distribuire una correzione senza presentare come attuale o affidabile una dichiarazione non più collegata al prodotto esposto.
Attori: docente che interpreta l'operatore fittizio, curatore DNA/Raiatea, checkpoint/pannello supervisionato, revisore e 4–6 relay. Esempio: Milazzo prepara menù cartacei fittizi, Venetico e Rometta hanno copie diverse. Gli studenti volontari portano piccoli aggiornamenti durante normali spostamenti, senza presumere collegamenti RF fra comuni.

## Perché PollicinoNet e bearer
La notifica della revisione è più piccola dell'intero menù. DISCOVERY per ID opaco e revisione candidata; EXACT per manifest e dichiarazione autentica riferita alla variante e al servizio simulato; SEMANTIC per spiegare che occorre una verifica, mai per dedurre ingredienti mancanti. LoRa per hint, revoche e richieste compatte entro limiti esistenti; BLE per schede brevi; Wi-Fi/Internet o USB per catalogo, manifest e stampe. Trasporto fisico per schede cartacee numerate. Relay store-and-forward non prendono decisioni sulla ricetta.

## Modello applicativo proposto
Record immutabile con authority_id, product_id, recipe_revision, service_scope (sede/data/lotto simulati), predecessor, dichiarazione ingredienti/allergeni fornita dall'operatore fittizio, completezza dichiarata, firma, scadenza, riferimento alla scheda esposta. Eventi di sostituzione revocano la dichiarazione precedente per il perimetro indicato e invalidano le viste derivate; conflitto o riferimento mancante implica UNKNOWN. Un responsabile locale verifica che ricetta e cartellino fisico corrispondano alla revisione autorizzata, con ricevuta separata. Il solo messaggio ricevuto non prova che il cartellino sia stato aggiornato. Nessun nodo può sapere che non esistano revisioni più recenti durante una partizione.
Stati: MOCK_DECLARATION_MATCHED (soltanto rispetto al manifest e verifica locale), UPDATE_REQUIRED, UNKNOWN, EXPIRED, CONFLICT. Nessuno stato SAFE_TO_EAT. V1 tardiva non può superare V2 già verificata. Se V2 manca o non è verificabile, bloccare la vista corrente e rinviare al responsabile; mantenere lo storico separato. Non inferire assenza di allergeni o contaminazione crociata.

## Software (proposta)
Tre cache SQLite e 24 sequenze deterministiche: revisione, revoca prima del manifest, duplicati, scadenza, cambio prodotto, stesso nome con ricetta diversa, riferimento mancante, pannello non aggiornato, autorità non valida, riavvio. Oracolo: registro fittizio dell'operatore e stato della scheda locale. Accettazione: zero regressioni a una revisione nota superata, zero associazioni errate, zero dichiarazioni correnti senza verifica locale e profilo valido; distinguere staleness rilevabile e revisione ignota. Misurare byte totali inclusi richieste/ricevute, latenza di correzione e casi irrisolti. Baseline: ripubblicare l'intero menù e confrontare con piccoli avvisi. Nessun test eseguito.

## Hardware e limiti
4–6 schede, due PC/pannelli, fogli fittizi con watermark ESERCITAZIONE, due contatti disgiunti e perdita controllata di connettività del laboratorio. Misurare consegne applicative, tempi fino a revisione locale e divergenza carta/display; non pubblicare verso utenti reali, non usare alimenti, non modificare servizi di mensa. Eventuale applicazione reale richiederebbe operatori competenti, conformità e validazione indipendente; mai alternativa alle informazioni obbligatorie o al controllo diretto dell'operatore.

## Privacy e sicurezza
Nessun dato sanitario, preferenza dietetica, identità di minori o posizione personale. Autenticazione dell'autorità proposta, verifica integrità, anti-replay, scope e scadenza; cache separata dalla produzione. Rate limit e dimensione massima dei manifest. Non promettere sicurezza alimentare.

## Distinzione e riferimento
UC-002, UC-107, UC-132 e UC-222 trattano avvisi, freschezza e visualizzazione; UC-360 corregge dispense; UC-377 riguarda composizione dei kit e lotti. Qui l'unità è la dichiarazione di una ricetta sostituita per un servizio fisico specifico e la corrispondenza esplicita con la scheda esposta, senza alcuna inferenza sanitaria. Il regolamento UE 1169/2011 (art. 9 e 44) è contesto per l'importanza delle informazioni, non una certificazione del prototipo: https://eur-lex.europa.eu/legal-content/it/TXT/?uri=CELEX%3A32011R1169 .
