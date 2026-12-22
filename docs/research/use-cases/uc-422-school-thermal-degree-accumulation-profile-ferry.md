# UC-422 — Orti scolastici: accumulo termico sopra soglia con metodo esplicito

**Stato (22 dicembre 2026):** proposta documentale; nessuna implementazione, misura fisica o previsione agronomica. Difficoltà media software, medio-alta per la misura. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema concreto
Due orti scolastici registrano temperature, ma non basta confrontare la media per capire quanto calore, secondo un modello dichiarato, si è accumulato sopra una temperatura di base. Il concetto agronomico di gradi-giorno (GDD) prevede diversi metodi di calcolo. Mescolare metodi o soglie rende il confronto scorretto. Vogliamo studiare un indicatore termico didattico, non prevedere fioriture o prescrivere interventi.

Esempio sintetico: 12 ore a 5 °C e 12 ore a 15 °C, base 10 °C. La media è 10 °C; applicando la soglia alla media si ottiene zero. Integrando l'eccesso positivo con un modello a gradino, invece, 12*5=60 °C·h, cioè 2,5 °C·giorno. Non sono due stime equivalenti: rispondono a due definizioni diverse.

## Attori e scenario
Docenti di Scienze/Informatica, logger, due sonde per confronto, collector e 3–5 board in orti scolastici autorizzati a Rometta/Venetico e possibile sede nei Peloritani. Ogni serie resta riferita alla propria postazione; le schede volontarie trasportano riepiloghi nei normali spostamenti fra checkpoint senza tracciamento. Nessuna copertura diretta o microclima misurato presunto.

## Perché PollicinoNet e bearer
Trasportare un piccolo record di accumulo termico, copertura e riferimento alla serie, invece di migliaia di campioni. LoRa per coordinate/riepiloghi compatibili col budget; BLE per scarico vicino; Wi-Fi/LAN, Internet opzionale, USB/SD o trasporto fisico per serie grezze. DISCOVERY segnala profilo e disponibilità; EXACT verifica il riepilogo o la serie recuperata, non la verità fisica della misura; SEMANTIC per grafici esplicativi.

## Profilo matematico candidato
Profilo P1 (didattico a gradino): E = somma(max(0,T_i - B) * dt_i), unità °C·h, durata in ore. E/24 esprime °C·giorno. Per blocchi disgiunti dello stesso flusso, soglia B, unità, modello e versione, sommare E e durata valida. Non estendere un campione oltre il massimo intervallo ammesso; lacune non valgono zero, indicare E osservato, copertura e stato INCOMPLETE. Non imputare valori. Se la soglia cambia, il solo E non basta a ricalcolare: recuperare i dati o un riepilogo adatto.
Profilo P2 (GDD min/max giornalieri): max(0,(Tmin+Tmax)/2-B) per giorno completo con regola di confine temporale fissata. Se la giornata è divisa, unire minimo e massimo e copertura prima di applicare la formula, non sommare GDD di frazioni di giornata. P2 non equivale a P1. Eventuali soglie superiori o metodi diversi richiedono un profilo separato.
Record: campagna, postazione/sensore/epoca, block_id e intervallo, policy di qualità, B, metodo/versione, unità, durata prevista/valida, risultato, riferimento EXACT alla serie. Duplicati idempotenti, sovrapposizioni e revisioni concorrenti non sommate alla cieca; ricalcolo del blocco interessato. Aritmetica intera scalata o razionale per il modello sintetico; dichiarare quantizzazione, overflow e incertezza fisica separatamente.

## Software immediato
24 fixture Python con dati sintetici: soglia attraversata, blocchi riordinati, duplicati, sovrapposizioni, intervalli mancanti, base diversa, min/max su confine giornaliero e confronto P1/P2. Oracolo centralizzato sui campioni validi; risultato identico nel profilo numerico dichiarato; nessun completo se manca copertura. Misurare dimensioni realmente serializzate, incluse intestazioni, e confronto con dati grezzi/compressi.

## Hardware necessario
3–5 schede, logger, sonde protette in condizioni ordinarie e riferimento indipendente; campagna breve supervisionata. Registrare tempi, condizioni di montaggio, campioni validi, consegne, byte e ritardi. Verificare che il riepilogo ricostruito coincida con i log di riferimento; non dedurre durata/temperature continue o validità agronomica dalla prova di rete.

## Privacy e sicurezza
Nessun dato personale, niente GPS degli studenti. Solo siti autorizzati e identificativi di campagna, manifest autenticati come requisito da verificare, limiti e validazione degli input; nessuna decisione automatica su irrigazione, fitofarmaci, alimenti o sicurezza.

## Anti-duplicati e fonti
UC-398 media temporale, UC-420 massimo run sopra soglia, UC-389 durata di bagnatura, UC-347 fenologia e UC-234 osservazioni negli orti. UC-422 isola l'integrale della parte positiva e la non equivalenza dei metodi giornalieri, non il tempo sopra soglia. Riferimenti sui metodi GDD: University of Florida IFAS https://ask.ifas.ufl.edu/publication/AE428 e Ohio State https://weather.cfaes.osu.edu/gdd/glossary.asp (consultati 22 dicembre 2026). Il profilo P1 è una scelta didattica e non un modello specifico di una coltura.
