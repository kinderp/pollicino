# UC-412 — Relay LoRa: finestre cieche durante la trasmissione

**Stato (19 dicembre 2026):** proposta documentale, non implementata né collaudata. Difficoltà media software, medio-alta per la prova fisica. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema e scenario
Un relay portatile B riceve oggetti da A e li inoltra a C. Se il ricetrasmettitore è half-duplex (può trasmettere oppure ricevere, non entrambe le cose contemporaneamente), B potrebbe perdere un messaggio di A proprio mentre trasmette verso C. Anche con link individualmente buoni, il relay può essere temporaneamente indisponibile. Esempio puramente virtuale: B trasmette nella finestra [2,4); A invia a B nella finestra [3,3.5). Non attribuire automaticamente la mancata ricezione a distanza, collisione fra due mittenti o guasto.

## Attori e perché PollicinoNet
A sorgente, B relay volontario, C destinatario, D ricevitore passivo di riferimento se disponibile, docente e collector. Prima banco fisso a Milazzo, poi checkpoint autorizzati a Venetico e Rometta con trasporto differito da parte dei volontari. Nessuna copertura intercomunale presunta. Lo store-and-forward consente di riprovare al contatto successivo; si valuta se separare **a livello di pianificazione applicativa** i periodi di ascolto e inoltro, senza cambiare il protocollo. DISCOVERY per riferimenti brevi; EXACT per microcapsule verificate; SEMANTIC non è prova di consegna.

## Bearer
LoRa per microcapsule e ricevute nei limiti del budget esistente; BLE/Wi-Fi per log e oggetti grandi; Internet facoltativo per confronto dopo il banco; USB/trasporto fisico per log. Disabilitare percorsi alternativi durante la prova LoRa e documentare la configurazione.

## Esperimento software proposto
Simulare tre nodi e un transceiver con intervalli RX/TX esclusivi, coda persistente, durata messaggi nota, turnaround configurabile non misurato e oracolo di eventi. Almeno 24 scenari con TX/RX disgiunti, sovrapposizione totale/parziale, confini, ritrasmissione, riavvio, log assenti e deadline. Confrontare FIFO di riferimento con finestre applicative di ascolto/inoltro a parità di budget, stesse offerte e seed. Registrare tentativi, completamenti, byte inclusi metadati, ritardi e coda residua. PASS correttezza: zero falsi ACK, nessuna ricezione dichiarata certa in intervallo escluso dal modello, nessuna perdita attribuita senza evidenza. Un vantaggio della policy non è garantito; riportare anche costi e risultati negativi.

## Hardware necessario e gate
3–4 schede, PC collector, riferimento temporale indipendente e possibilmente monitor RX/TX passivo. Verificare che il modello di radio effettivamente disponibile sia half-duplex e che gli eventi esistenti permettano di osservare finestre TX/RX; non modificare firmware/driver per ottenerli. Ripetere coppie di prove statiche con stessi messaggi e geometria, controllare che A sia udibile quando B ascolta; distinguere emissione osservata da richiesta di TX. Se i log non consentono attribuzione, classificare UNKNOWN. Rispettare configurazione radio autorizzata, budget di airtime e condizioni locali, interrompere se non controllabili. Misurare solo nel banco: tasso di accettazione applicativa, sovrapposizioni osservabili, ritardo e byte. Non estrapolare copertura o autonomia.

## Privacy e sicurezza
Solo ID di prova e contenuto artificiale; niente GPS, indirizzi domestici, identificativi studenti o traiettorie; accesso limitato ai log, cancellazione a fine campagna, nessuna interferenza intenzionale con reti altrui. Manifest autenticato e deduplica come requisiti da verificare, non garanzie già dimostrate.

## Novità
UC-265 studia sovrapposizione di due mittenti verso un RX; UC-277 localizza perdite lungo la pipeline; UC-304 studia contatti brevi concorrenti; UC-313 coesistenza di bearer e UC-321 finestre geografiche disgiunte. Qui la variabile isolata è lo stato TX del **medesimo ricevitore atteso**, con confronto di pianificazione applicativa. Non implica difetto del codice attuale.

Riferimento: [RFC 9171, introduzione](https://www.rfc-editor.org/rfc/rfc9171.html) per store-carry-forward; non si assume conformità BPv7. Verificare datasheet della specifica scheda prima della prova.

[Catalogo](CATALOG.md) · [Indice 19 dicembre](INDEX-2026-12-19.md).
