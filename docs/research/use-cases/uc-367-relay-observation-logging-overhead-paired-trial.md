# UC-367 — Relay LoRa: quanto il logging altera il servizio osservato?

**Stato (4 dicembre 2026):** proposta documentale, non implementata né testata. Difficoltà media (banco fisico medio-alta). Priorità alta. PHY LoRa congelato, MAC, driver e firmware invariati.

## Problema, attori e scenario Messina
Quando si collaudano le schede degli studenti, registrare ogni passaggio può occupare CPU, buffer e canale seriale, alterando proprio la consegna che vogliamo misurare. Non è un effetto già osservato su PollicinoNet. Docente, mittente, relay, destinatario indipendente, PC collector. Primo banco a Milazzo; replica a Venetico o Rometta, poi eventuali relay volontari che portano capsule fra checkpoint autorizzati senza presupporre copertura intercomunale.

## Perché PollicinoNet e bearer
In una rete intermittente anche una piccola pausa può consumare una finestra utile. Separiamo servizio da osservazione: DISCOVERY per disponibilità del servizio; EXACT per identificativi e ricevute autentiche; nessuna inferenza SEMANTIC promossa a misura. LoRa per capsule compatte con adapter esistente, BLE se disponibile per diagnostica, Wi-Fi/Internet per report, USB o trasporto fisico per log. Non inviare log verbosi via LoRa.

## Esperimento software proposto
Simulatore a eventi con 4 nodi, 12 coppie di sessioni, 8 capsule per sessione; identico seed, finestre e payload in ogni coppia. A: contatori minimi; B: log dettagliato con costo di formattazione e I/O configurabile. Iniettare ritardi e saturazione della coda di logging, perdita del logger, crash e ricevute duplicate. Separare coda del servizio da coda diagnostica. Confrontare accettazioni entro finestra, backlog, ritardi applicativi, overhead byte/tempo modellato e record diagnostici mancanti; non convertire il costo simulato in misura radio. Conservare il denominatore pianificato e classificare UNKNOWN quando manca un testimone. Criteri: nessuna perdita silenziosa della custodia, nessuna falsa ricevuta e conteggi esatti delle lacune diagnostiche. Non richiedere un peggioramento per considerare valida la prova.

## Hardware necessario e protocollo
4 schede, 2 PC, alimentazione identica e destinazione indipendente che registra gli ID accettati. Alternare A/B e B/A, stesso profilo radio congelato, posizioni, payload, ritmo autorizzato, budget e versione. Usare configurazioni di logging applicativo/host già esposte; se non disponibili, limitarsi al simulatore e sottoporre separatamente eventuale harness applicativo a review. Non alterare firmware o disabilitare controlli di sicurezza. Misurare durata delle operazioni di logging sullo stesso clock locale, overflow, consegne e latenza con incertezza; non attribuire perdite RF senza evidenza indipendente. USB solo se mantiene comparabili alimentazione e carico; mai saturare deliberatamente il canale radio. Nessun risultato fisico in questo documento.

## Privacy e sicurezza
Payload sintetici, ID di campagna temporanei, log locali minimizzati, no GPS né identificativi studenti, nessuna chiave o payload privato nei log. Controllo accessi e scadenza log, autenticazione delle ricevute e stop locale. I log diagnostici non attestano la verità di un evento senza riscontro.

## Non duplicazione e fonti
UC-062 raccoglie diagnostica dopo guasti, UC-178 controlla lacune e denominatori, UC-277 localizza perdite lungo i livelli, UC-313 isola la coesistenza di bearer e UC-361 il carico storage. Qui la variabile indipendente è il costo dell'osservazione stessa, confrontato a servizio invariato e con evidenza esterna. Non richiede cambi PHY.
- [Espressif, ESP-IDF Logging library](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/log.html): formattazione e output dei log hanno costi; non prova un effetto sulla configurazione reale di PollicinoNet.
