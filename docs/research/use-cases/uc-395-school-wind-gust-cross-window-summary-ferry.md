# UC-395 — Osservatorio scolastico: raffiche di vento al confine fra segmenti

**Stato (13 dicembre 2026):** proposta documentale, non implementata né testata. Difficoltà media software, medio-alta misure. PHY LoRa congelato, MAC, firmware e driver invariati. Nessun servizio meteo operativo.

## Problema e scenario Messina
Un anemometro salva segmenti di velocità del vento. La raffica didattica è il massimo di una media mobile di tre campioni consecutivi da un secondo, non il massimo di un singolo campione. Una raffica può attraversare il confine fra due segmenti: conservare solo i massimi interni la perde. Esempio sintetico: A=[1,1,9], B=[9,9,1] m/s; il massimo delle medie interne è 19/3, mentre la finestra [9,9,9] che attraversa il confine vale 9 m/s. Un campione mancante non è calma di vento.

Attori: due stazioni autorizzate (Milazzo e Rometta, poi un sito dei Peloritani), docente, logger, collector, 3–5 relay volontari. I relay conservano e inoltrano segmenti compatti durante incontri successivi, senza GPS personale. Ogni stazione si analizza separatamente; non si uniscono campioni di siti differenti per ottenere una raffica locale.

## PollicinoNet e bearer
DISCOVERY annuncia finestre e versioni disponibili; EXACT trasporta record e manifest verificabili; SEMANTIC mostra massimo osservato, copertura e limiti. LoRa per piccoli riepiloghi e richieste di segmenti entro budget; BLE per acquisizione locale; Wi-Fi/Internet/USB o trasporto fisico per serie complete, profili e calibrazione. Nessun trasferimento in tempo reale obbligatorio.

## Riepilogo ricomponibile proposto
Per segmenti disgiunti dello stesso flusso e stessa epoca: ID, indice e intervallo, cadenza, unità, profilo sensore/filtraggio, conteggio atteso/valido, somma, massimo delle finestre interne valide e primi/ultimi fino a k-1 campioni con posizioni e validità (k=3 nel modello didattico). Conservare il bordo anche se il segmento ha meno di k campioni. Unire segmenti adiacenti, calcolare solo finestre trasversali con k campioni consecutivi validi, aggiornare i bordi per unioni successive. Somma/conteggio per la media dei campioni validi, non media semplice delle medie. Duplicati idempotenti, conflitti/overlap in quarantena fino a risoluzione, profili incompatibili non aggregabili. Non collegare finestre attraverso un gap, reset o epoche diverse. Massimo osservato con lacune è un limite inferiore del massimo della serie campionata completa, non un massimo fisico certo. Identificare finestra di origine e incertezza strumentale. Tre secondi è un profilo sperimentale, non certificazione WMO; risposta dinamica e cadenza reale vanno verificate.

## Software, hardware e criteri
Python: 24 serie sintetiche (picchi interni e trasversali, segmenti lunghi/corti, campioni mancanti, duplicati, consegna fuori ordine, cambio epoca). Oracle sulla serie campionata completa o sulle sole finestre valide per i casi con lacune. Baseline: massimo dei picchi locali senza bordo. Criteri proposti: coincidenza esatta con oracle usando interi scalati o frazioni, nessuna finestra costruita attraverso lacuna, nessuna falsa completezza. Misurare byte del riepilogo rispetto alla serie grezza e costo di calcolo; non dichiarare vantaggi senza esecuzione.
Hardware futuro: 3–4 schede, due anemometri con cadenza e risposta documentate, logger e riferimento indipendente; prova a banco protetta con ventilatore a bassa velocità sotto supervisione, poi installazione fissa autorizzata senza accesso a tetti o maltempo. Registrare profilo, posizionamento, orario, campioni mancanti e ricevute applicative. Nessuna copertura radio fra comuni presunta.

## Privacy/sicurezza
Solo ID di stazioni autorizzate e misure ambientali, nessuna posizione di persone o dato domestico. Manifest autenticati, controllo unità, limiti numerici, quote, integrità e versioni. Non usare per allerte, navigazione o decisioni di sicurezza.

## Anti-duplicati e riferimento
UC-350 aggrega direzione circolare; UC-264 studia brezza e tempi, UC-131 lacune, UC-153 freschezza. UC-395 isola la perdita delle finestre mobili ai confini dei segmenti e il costo dei metadati di bordo.
Riferimento tecnico: https://digital.weather.gov/staticpages/definitions.php (distingue velocità sostenuta e raffica su finestra breve; il nostro esempio è didattico e non una previsione NWS).
