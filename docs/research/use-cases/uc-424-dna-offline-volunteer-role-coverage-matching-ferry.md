# UC-424 — DNA: copertura dei ruoli in un evento scolastico offline

**Stato (23 dicembre 2026):** proposta documentale, non implementata né collaudata. Difficoltà media/medio-alta. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema, attori e scenario Messina
Per una dimostrazione di robotica a un open day servono due persone nello stesso intervallo: una al banco accoglienza e una al banco tecnico. Se il solo volontario A sa svolgere entrambi i ruoli, due match indipendenti possono assegnarlo due volte, anche quando il numero totale di volontari è sufficiente ma gli altri non sono idonei. Esempio: A può fare accoglienza o tecnica, B solo accoglienza. Assegnare A all'accoglienza impedisce la copertura; assegnare B all'accoglienza e A alla tecnica risolve il problema. Sono ruoli didattici fittizi, non turni reali o servizi essenziali.

Attori: coordinatore adulto, volontari adulti simulati con ID di prova, curatori di Milazzo, Venetico e Rometta, DNA/DNATrace come candidati per matching e storico, checkpoint e 4–6 relay degli studenti. I relay portano solo oggetti autorizzati, non fanno selezione delle persone.

## Perché PollicinoNet e bearer
Le disponibilità e i requisiti di ruolo sono piccoli e possono raggiungere il coordinatore anche in momenti diversi. Store-and-forward significa conservare una capsula fino a un successivo contatto utile. DISCOVERY per ID opaco, classe di evento e revisione; EXACT per proposte, disponibilità e decisioni autenticate; SEMANTIC per spiegare i vincoli. LoRa: hint e stati minimi entro budget verificato; BLE: sincronizzazione vicina; Wi-Fi/Internet: manifest completi e revisioni; USB o trasporto fisico gestito: pacchetti autorizzati. Non si presume copertura radio diretta.

## Meccanismo candidato
Per una fascia unica fissata, modellare un grafo bipartito: a sinistra gli slot distinti richiesti (anche più posti per ruolo), a destra i volontari disponibili con qualifiche verificate dal coordinatore. Un arco esiste solo se tutti i requisiti e il consenso per quel ruolo sono validi nella revisione dichiarata. Cercare un matching di cardinalità massima, con una persona assegnata al massimo a uno slot simultaneo. Conteggi per ruolo o matching greedy non bastano. Per più fasce o vincoli aggiuntivi servirà un modello di scheduling separato; non fa parte del primo pilot.

Manifest di evento, slot, requisito, revisione, scadenza, disponibilità autorizzata, ID di decisione e digest della vista su cui è stata elaborata. Stati PROPOSED, PARTIAL, UNKNOWN, CONFIRMED, WITHDRAWN. Una cache può mostrare candidati, non garantire copertura attuale. Solo il coordinatore unico può confermare dopo verifica di disponibilità e accettazione esplicita, registrando atomicamente l'intero piano; una rinuncia invalida il piano interessato e richiede nuova decisione. La disconnessione impedisce di garantire ricezione tempestiva delle rinunce: visualizzare sempre revisione e freschezza. Nessun assegnamento automatico a persone reali.

## Software subito (proposto)
18 fixture di matching a una fascia, incluse due persone e due ruoli, più slot identici, ruolo senza candidati, duplicati, revoca tardiva, revisione e riavvio di tre cache. Confrontare enumerazione esaustiva delle piccole istanze e matching bipartito; registrare copertura, slot scoperti, decisioni rifiutate e byte applicativi. PASS: massimo matching concorde con oracolo; nessuna assegnazione simultanea duplicata o non idonea; nessuna cache scaduta dichiarata copertura certa. Per il pilot non servono dati personali.

## Hardware
4–6 schede e due PC, tre checkpoint autorizzati in aula; scambio di annunci sintetici e cartellini di ruolo con revisioni; confronto della vista finale con il registro del coordinatore. Misurare consegne, ritardi e byte per bearer; eventuali prove territoriali solo durante spostamenti normali e volontari. Nessuna attività dipende dal servizio.

## Privacy e sicurezza
Pseudonimi a scadenza, nessun orario nominativo degli studenti, contatti privati o qualifiche sensibili diffusi; autorizzazione, consenso revocabile, autenticazione, protezione replay, limiti di retention. I relay non devono leggere disponibilità riservate. Nessun dispatch reale, nessuna graduatoria personale.

## Anti-duplicati e contesto
UC-059 abbina offerte di competenze a bisogni; UC-194 tratta prenotazione esclusiva di un bene; UC-403 verifica intersezione temporale di risorse. Qui il nuovo vincolo è la copertura simultanea di più posti con candidati alternativi e non riutilizzabili. Riferimento generale: https://developers.google.com/optimization/assignment e https://developers.google.com/optimization/service/scheduling/workforce_scheduling . Nessuna nuova garanzia applicativa approvata.
