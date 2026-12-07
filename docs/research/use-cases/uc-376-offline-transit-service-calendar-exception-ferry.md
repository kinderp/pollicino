# UC-376 — Orari scolastici dei trasporti offline: calendario ed eccezioni verificabili

**Stato (7 dicembre 2026):** proposta documentale, non implementata né testata; difficoltà media (medio-alta per integrare feed reali). Nessun cambiamento a PHY LoRa congelato, MAC, firmware o driver.

## Problema e scenario
Un ragazzo consulta l'orario cached di un autobus dopo una giornata di lezioni. La corsa normalmente esiste il lunedì, ma in una data particolare il calendario dell'operatore prevede un servizio diverso. Un aggiornamento può raggiungere la cache in ritardo; mostrare una corsa come garantita soltanto perché è nel calendario settimanale è fuorviante. Anche una corsa dopo mezzanotte può appartenere al giorno di servizio precedente.
Scenario **fittizio**, non orario reale: checkpoint scolastici autorizzati a Milazzo, Spadafora, Rometta e Venetico; un docente pubblica un mini-orario dimostrativo, due cache offline mostrano il calendario e relay volontari trasportano aggiornamenti durante normali spostamenti. Nessuna installazione su mezzi pubblici, nessuna copertura radio fra comuni presunta.

## Attori, PollicinoNet e bearer
Curatore del calendario, cache, app consultabile offline, verificatore e 4–6 relay. Store-and-forward permette di distribuire una piccola eccezione senza riscaricare sempre il pacchetto completo.
- DISCOVERY: identificativo breve del feed e revisione disponibile, eventuale giorno interessato.
- EXACT: snapshot/manifest completo, identità dell'autorità, calendario, eccezioni e riferimenti esatti a fermate e corse; verifica del digest e autenticità. Non si presume che un hint sia sufficiente.
- SEMANTIC: descrizione leggibile, non fonte autoritativa.
- LoRa per avvisi compatti e richieste compatibili con gli adapter esistenti; BLE per sync vicino; Wi-Fi/Internet per feed completo e fonte pubblica autorizzata; USB/SSD o trasporto fisico per cache. Nessun nuovo protocollo radio.

## Modello e invarianti
Proposta di record: `CalendarSnapshot={authority,feed_id,revision,manifest_hash,agency_timezone,valid_date_range,service_id,weekday_mask,exceptions,trip_refs,verified_at,policy}`. Eccezione con data di servizio, add/remove e riferimento alla revisione esatta. Un delta dipendente da una base assente resta pendente; una correzione non va applicata a una versione diversa. Pubblicazione locale atomica soltanto dopo controllo di tutte le dipendenze; a revisione in conflitto, incompleta o scaduta mostrare stato esplicito, non cancellazione inventata. Assenza di aggiornamenti non dimostra validità attuale. Selezionare date nel fuso dell'operatore e rispettare la semantica GTFS del giorno di servizio e delle ore oltre 24:00, inclusi cambi d'ora. Distinguere ORARIO_PROGRAMMATO da STATO_REALE_SCONOSCIUTO; non promettere la presenza del mezzo.
Esempio toy: servizio feriale alle 08:00; eccezione per un martedì dimostrativo lo rimuove e aggiunge servizio festivo alle 09:00. Se l'eccezione esatta viene ricevuta e validata, mostrare la seconda corsa programmata; se arriva solo un hint di nuova versione, segnalare aggiornamento pendente.

## Software subito
Tre cache, 14 giorni artificiali, due revisioni di feed, 8 eccezioni; includere delta senza base, aggiornamenti duplicati/invertiti, giorno di servizio oltre mezzanotte, ora legale e rollback. Generare oracle da un pacchetto completo autorizzato; confrontare ciascuna risposta per trip/data con oracle soltanto quando la revisione richiesta è completa; per le altre registrare stale/unknown. Contare byte di controllo, richieste e falsi orari presentati come verificati. Gate proposto: zero misclassificazioni sul fixture completo; zero promozioni di revisioni incomplete e nessuna affermazione di puntualità.

## Hardware reale
4–6 schede, due PC e cache locali isolate, prova al banco con due finestre disgiunte: fonte -> relay; relay -> cache. Poi postazioni autorizzate con relay volontari. Misurare solo consegne applicative, tempo di propagazione, byte e percentuale di snapshot effettivamente consultabili. Nessuna misura ancora eseguita.

## Privacy e sicurezza
Dati pubblici o sintetici, licenze rispettate, fonti versionate, autenticazione e parser con limiti, niente posizione degli utenti, biglietti o itinerari personali. Interfaccia marcata DEMO; non usare il prototipo per pianificare spostamenti reali. Dati di operatore autentici solo con fonte e condizioni autorizzate.

## Originalità e riferimento
UC-025 usa gli orari per pianificare contatti, UC-055 trasporta ritardi/cancellazioni e osservazioni realtime, UC-067 risolve nomi di servizi. UC-376 risolve invece la materializzazione atomica di **calendari programmati con eccezioni datate e giorno di servizio**, senza inferire lo stato reale. UC-301 tratta disponibilità della rete durante chiusure, non semantica di orari pubblici.
- [GTFS Schedule Reference](https://gtfs.org/documentation/schedule/reference/): calendar, calendar_dates, trips, stop_times, tipi Date/Time; ispirazione, nessuna affermazione di conformità completa.
