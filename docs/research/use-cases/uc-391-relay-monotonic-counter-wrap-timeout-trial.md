# UC-391 — Relay: timeout e scadenze locali durante il wrap del contatore

**Stato (12 dicembre 2026):** proposta documentale, non implementata né collaudata. Difficoltà media in software, medio-alta per qualificazione embedded. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema e storia concreta
Una scheda portatile rimane attiva a lungo. Il contatore di tempo locale ha un numero finito di valori: quando raggiunge il massimo torna a zero (wrap). Un confronto ingenuo fra valore attuale e deadline può far scadere subito un lavoro oppure lasciarlo in attesa troppo a lungo. Il problema riguarda i timeout locali di servizio, non l'orario civile né la data di validità firmata di una capsula.

Esempio didattico: contatore artificiale a 8 bit (0..255), inizio 250, timeout 20 tick. Dopo il wrap, a 5 sono trascorsi 11 tick; a 14 ne sono trascorsi 20. La differenza modulo 256 è valida soltanto se l'epoca di avvio è identica e si può garantire che sia trascorso meno di un giro completo. Non si presume che la scheda reale abbia questo contatore o questa frequenza.

## Attori e scenario Messina
Docente, host di prova, relay A/B, destinatario C e osservatore indipendente. Prima banco a Milazzo, poi checkpoint autorizzati a Venetico e Rometta con schede portate volontariamente dagli studenti in incontri disgiunti. Nessuna copertura intercomunale presunta; nessun percorso personale registrato.

## Perché PollicinoNet e bearer
Lo store-and-forward dipende da code e timeout di durata maggiore di un singolo contatto. Un timeout locale non deve essere confuso con una ricevuta, una revoca o una scadenza applicativa.
- LoRa: piccoli messaggi e ricevute entro adapter e budget esistenti, solo dopo verifica di compatibilità.
- BLE/Wi-Fi: controllo locale o esportazione dei log in sessioni separate.
- Internet/USB/SD: raccolta differita dei risultati e configurazioni di test, senza percorso nascosto durante il braccio LoRa.
- DISCOVERY non prova la consegna; EXACT per record/ricevute verificate; SEMANTIC non è valido per decisioni temporali autorevoli.

## Modello minimo proposto
clock_id, boot_epoch, counter_width, tick_unit, start_tick, current_tick, timeout_ticks, bounded_elapsed_evidence, object_id, outcome. Stati WAITING, LOCAL_TIMEOUT, TIME_UNKNOWN; ricevuta e custodia restano stati indipendenti. Nessuna scadenza globale dedotta da un timer locale. Usare aritmetica modulare soltanto con limite dimostrabile sul tempo trascorso, oppure un contatore esteso/servizio timeout idoneo. Dopo reboot, sospensione non caratterizzata o possibile giro intero, rivalutare con evidenza indipendente; conservare la custodia secondo la policy autorizzata, non cancellare o autorizzare automaticamente. Non resettare il budget radio al wrap.

## Prova software proposta (non eseguita)
Oracle con tempo intero non limitato; simulare timer a 8 e 16 bit, 24 casi deterministici: prima/durante/dopo wrap, deadline esatta, più giri, reboot, tick unit incompatibile, sospensione, duplicati e ricevute tardive. Confrontare confronto diretto, differenza modulare con precondizioni, contatore esteso. Misurare errori di scadenza anticipata/tardiva, stati ambigui e perdita di custodia. PASS: 0 decisioni divergenti dall'oracle nei casi qualificati, tutti i casi ambigui marcati UNKNOWN finché non riconciliati, 0 false ricevute, 0 eliminazioni indebite. Nessun test già eseguito.

## Prova hardware necessaria
3–4 schede, due PC, osservatore temporale indipendente. Verificare prima contatore, granularità, comportamento in sleep/reset dell'adapter effettivo; usare un clock applicativo iniettabile nel solo harness, se disponibile e approvato. Confrontare baseline e attraversamento artificiale del wrap con medesima configurazione radio, stessi oggetti e contatti. Il test accelerato non prova da solo il comportamento del timer nativo: quello richiede successiva verifica reale, senza modifiche al PHY/firmware nella presente attività. Misurare durata effettiva, timeout, ricevute, budget e stato persistente; arrestare se i limiti di trasmissione non sono verificabili.

## Privacy e sicurezza
Identificativi di campagna pseudonimi, nessun log di posizione o orario personale; autenticare eventi e ricevute, limitare retry e mantenere il budget radio indipendente. Nessun impiego di sicurezza critica. Dati sintetici; log dettagliati su host autorizzati.

## Novità rispetto al catalogo
[UC-020](uc-020-trusted-time-checkpoint-ferry.md) e [UC-123](uc-123-opportunistic-clock-offset-drift-calibration-ferry.md) affrontano orario/offset/deriva; UC-302 il rollover del contatore di pioggia; [UC-138](uc-138-dead-letter-nondelivery-resolution-courier.md) l'esito di mancata consegna; [UC-253](uc-253-power-cut-durable-custody-flash-write-budget.md) la persistenza. Qui la variabile isolata è il wrap del timer locale durante una finestra di attesa, non il protocollo di sincronizzazione. Riferimento tecnico: [FreeRTOS xTaskCheckForTimeOut](https://freertos.org/Documentation/02-Kernel/04-API-references/03-Task-utilities/10-xTaskCheckForTimeOut), non prova che il firmware corrente abbia un difetto o usi questa API.

Torna al [catalogo](CATALOG.md) e all'[indice giornaliero](INDEX-2026-12-12.md).
