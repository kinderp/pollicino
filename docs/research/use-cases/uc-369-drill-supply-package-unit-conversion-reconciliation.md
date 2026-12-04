# UC-369 — Protezione civile / DNA: inventari di esercitazione tra colli e unità singole

**Stato (4 dicembre 2026):** proposta documentale non implementata/testata; EXERCISE_ONLY, non servizio operativo. Difficoltà medio-alta. PHY LoRa congelato, MAC, driver e firmware invariati.

## Problema, attori e scenario Messina
Un deposito scolastico simulato comunica 3 scatole da 12 pezzi, un secondo 8 pezzi. Dopo l'apertura di una scatola il registro riceve anche i 12 pezzi contenuti: sommare collo e contenuto crea scorte inesistenti. Se il formato della confezione cambia, una vecchia conversione può essere errata. Attori: docenti responsabili, due depositi simulati, DNA per opportunità di scambio, collector, relay studenti e custodi dei cartoncini. Sedi ipotetiche autorizzate a Milazzo, Spadafora, Rometta o Venetico. Nessuna copertura radio presunta. Solo cancelleria o gettoni fittizi, nessun bene essenziale reale o distribuzione a popolazione.

## Perché PollicinoNet e bearer
Gli eventi piccoli di apertura, riconteggio, trasferimento e ricezione sopravvivono alle disconnessioni. LoRa per eventi compatti e richieste; BLE/Wi-Fi per cataloghi e riconciliazioni; Internet opzionale; QR o trasporto fisico delle etichette e dei beni. DISCOVERY annuncia possibili risorse; EXACT lega versione della conversione, identificativi ed eventi; SEMANTIC suggerisce un match senza autorizzare il prelievo. DNA mostra solo disponibilità confermata entro lo scope del custode e distingue in transito o incerta.

## Modello e invarianti
Identità del tipo di bene e unità di base, versione della composizione, ID del collo fisico e custode, ID evento, predecessore/epoca, quantità intera non negativa, stato sigillato/aperto/in transito/ricevuto/contestato, firma e riferimento evidenza. Un collo da 12 e i suoi figli non possono essere contemporaneamente disponibili nel conteggio. Apertura autorizzata consuma la rappresentazione del collo e genera i figli verificati; eventuale differenza viene registrata con rettifica esplicita, non inventata. Un collo di composizione ignota o mista non va moltiplicato per una conversione generica. Conservare separatamente richiesta, prenotazione, uscita, ricezione e consumo. Autorità unica per ciascun collo/insieme di stock, transizione atomica locale e quarantena dei conflitti; la partizione non garantisce disponibilità globale. Una ricevuta tecnica non prova presenza fisica.

## Software subito
Tre depositi virtuali, 12 colli sintetici con due formati (6 e 12 unità), 8 richieste, eventi di apertura, trasferimento, conteggio difforme, revisioni di confezione, replay, crash e ricezione fuori ordine. Confrontare somma ingenua con ledger che conserva unità base e genealogia. Usare un oracolo sintetico di stock; per stato confermato verificare conservazione delle quantità salvo entrate/uscite/rettifiche esplicite; zero doppi conteggi padre/figlio e nessun nuovo rilascio su stato incerto. Conflitti e conversioni sconosciute non devono risultare come zero né come disponibilità certa. La convergenza riguarda eventi validi ricevuti e autorità definite, non tutti i beni fisici.

## Hardware e privacy
4–5 schede LoRa, 2 PC, scatole e gettoni, etichette QR, due banchi e docente revisore. Aprire e riconteggiare fisicamente, trasportare il collo separatamente dalla capsula con finestre A→B→C disgiunte, confrontare con registro indipendente. Nessun dato di beneficiari, scorte di emergenza reali, ubicazioni sensibili, messaggi pubblici o autorizzazioni operative. Token di esercizio, autenticazione, protezione replay, policy di lettura e revisione umana. Nessun risultato fisico o certificazione di preparazione.

## Non duplicazione e fonte
UC-015 riguarda il ledger generale di risorse, UC-200 le decisioni in esercitazione, UC-291 la validità delle ispezioni, UC-344 la trasformazione di un bene donatore in parti, UC-365 la restituzione di copie. Qui si tratta di quantità fungibili, gerarchie di confezionamento versionate e conservazione delle unità durante apertura e trasferimento; non è un nuovo ledger generico né una prenotazione di oggetti singoli.
- [GS1 US, Packaging Levels in Data Hub](https://www.help.gs1us.org/packaging-level): distingue unità, confezioni intermedie, colli e pallet; riferimento concettuale, non dichiarazione di conformità GS1.
