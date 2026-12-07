# UC-377 — DNA / DNATrace: individuare i kit che contengono una parte di un lotto

**Stato (7 dicembre 2026):** proposta documentale, non implementata/testata; difficoltà medio-alta. Solo esercitazione con materiali innocui. PHY LoRa congelato, MAC, firmware e driver invariati.

## Problema concreto
Un laboratorio distribuisce clip di plastica dimostrative provenienti da due lotti. Altri laboratori le incorporano in kit didattici, poi sostituiscono alcune clip. Se emerge un problema fittizio con un lotto, un semplice registro di consegne non dice quali kit contengano *ancora* una parte interessata. Si rischia di dimenticare kit indiretti, o di dare per sicuro un kit con storia incompleta.
Esempio: lotto L1 -> clip C1 -> kit K1; lotto L2 -> clip C2 -> kit K2. In K1 viene poi montata C3 di L2. Un avviso su L1 riguarda K1 storicamente; la sua attuale composizione richiede una sostituzione fisica documentata e verifica autorizzata. Se la sostituzione non è provata, K1 resta da controllare. K2 è escluso dal perimetro **noto** solo se la sua composizione è completa.

## Attori e rete
Laboratori maker a Milazzo, Venetico e Rometta (ipotetici), custodi docenti, DNA per disponibilità/ricerca, DNATrace come possibile provenienza non personale, collector, relay studenti volontari. Lavorare con clip, cartoncini e supporti non critici scolastici; non su batterie, componenti elettrici, mezzi o dispositivi di sicurezza reali.
La rete porta in differita eventi di montaggio/smontaggio, richieste di prove e avvisi firmati, senza richiedere un inventario centrale raggiungibile. Non confondere arrivo dell'avviso, composizione documentata, ispezione fisica e autorizzazione al riuso.

## Bearer e contratti
- DISCOVERY: handle temporaneo di un avviso e classe di bene, ricerca dei manifest autorizzati; niente inventario personale.
- EXACT: identificativi del lotto/pezzo/kit, eventi con revisione e prove, hash dei manifest e firma; SEMANTIC: spiegazione dell'impatto, non decisione di sicurezza.
- LoRa per capsule compatte di avviso, richieste e stati; BLE/QR per consultazione locale delle etichette; Wi-Fi/Internet per distinta base, evidenze e riconciliazione; USB/SSD per fascicoli; trasporto fisico per materiali. L'avviso non presuppone che un mezzo sia raggiungibile.

## Modello e invarianti
`AssemblyEvent={event_id,kit_id,part_id,lot_id,operation:INSTALL|REMOVE|REPLACE,assembly_revision,predecessor_hash,authority,observed_at,evidence_hash,signature}`. Modello: grafo di composizione corrente derivato da eventi autorizzati, storico append-only; supportare kit annidati con controllo cicli e limiti. Una parte serializzata non può risultare installata in due kit contemporaneamente nel medesimo scope; conflitti quarantinati, dati mancanti marcati UNKNOWN. Per lotto senza seriali usare allocazione esplicita, senza inventare identità.
Un avviso di esercitazione indica lotto, revisione, ambito e autorità; calcolare i kit potenzialmente interessati, separando esposizione storica, composizione corrente verificata, composizione ignota e stato dell'ispezione. Non usare l'assenza di un arco come prova che il kit sia privo del lotto. Un evento REMOVE tardivo non equivale a rilascio del bene; serve controllo fisico del docente. Non esiste garanzia di completezza globale durante una partizione.

## Software subito
12 kit fittizi, 24 parti, 3 lotti, 3 sedi virtuali; traccia di montaggio annidato, rimozioni, sostituzioni tardive, duplicati, manifest parziali, conflitti, autorità errata. Calcolare insieme dei kit interessati e dei kit ignoti da un oracle di composizione esplicita. Confrontare ricerca del solo lotto in inventario e cammino inverso nel grafo con provenienza. Gate: zero falsi 'esclusi dal perimetro' rispetto all'oracle nei dati completi; zero esclusioni quando la composizione richiesta è ignota; mai due installazioni confermate della stessa parte. Nessuna simulazione ancora eseguita.

## Hardware reale
4–5 schede, due PC, QR stampati, clip innocue e tre kit didattici. Un docente prepara una distinta base di riferimento e conduce un richiamo **simulato**. Un relay consegna prima l'avviso, un altro la sostituzione documentata; verificare manualmente l'effettiva composizione e registrare il tempo di convergenza con misure. Solo dopo il banco: checkpoint autorizzati. Niente tracciamento di spostamenti personali o copertura radio presunta.

## Privacy e sicurezza
Scope dei custodi, autenticazione, accessi per ruolo, identità di asset non di minori, minimizzazione dei manifest e delle foto, replay/duplicati e input limitati. Vietato usare il prototipo come sistema ufficiale di richiamo o certificazione; in un evento reale si seguono immediatamente procedure ufficiali, non si attende LoRa.

## Originalità e riferimento
UC-227 propaga richiamo e stati di ritiro per un lotto, UC-042/080 trattano custodia/condizione, UC-293 compatibilità, UC-344 recupero da donatore, UC-369 quantità di colli. UC-377 studia il **grafo delle installazioni correnti e storiche, attraversamento transitivo dei kit e propagazione selettiva del perimetro di impatto**, incluse parti rimosse e composizioni ignote.
- [GS1 EPCIS TransformationEvent](https://ref.gs1.org/epcis/TransformationEvent): relazione fra input e output di trasformazioni; riferimento concettuale, non schema EPCIS implementato.
