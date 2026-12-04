# UC-368 — Romeo / rover: odometria delle ruote e distanza realmente percorsa

**Stato (4 dicembre 2026):** proposta documentale non implementata/testata. Difficoltà media-alta. PHY LoRa congelato, MAC, driver e firmware invariati.

## Problema, attori e scenario
Un rover data mule può stimare di aver percorso 2 m quando il riferimento esterno indica 1,7 m (esempio artificiale). Encoder, raggio effettivo delle ruote e slittamento possono alterare la stima. Un comando di movimento non è una misura; un arrivo stimato non è una consegna. Docente, Romeo o rover didattico con encoder se disponibili, osservatore, due checkpoint, relay e collector. Laboratorio a Milazzo, replica su altro banco a Venetico; studenti trasportano i riepiloghi tra sedi, non il robot su strada.

## Perché PollicinoNet e bearer
Consente di confrontare le prove offline fra laboratori e richiedere solo le tracce interessanti. LoRa: ID sessione, distanza stimata/riferimento, qualità, hash e ricevuta compatta; BLE/Wi-Fi: tracce encoder e file; Internet opzionale per rapporto; USB/trasporto fisico per log. DISCOVERY trova evidenze; EXACT verifica manifest e tracce; SEMANTIC descrive candidati di errore, non una misura né un'autorizzazione di moto.

## Dati e software
Manifest: run_id, robot_profile_hash, controller/config/calibration_id, metodo odometria (comando o feedback), unità, riferimento iniziale/finale, distanza stimata, distanza di riferimento e incertezza, surface_id non geografico, completezza, evidence_hash, revisione e firma. In Python generare 24 tratti rettilinei sintetici (12 coppie nominale/errore introdotto), con raggio sbagliato, slittamento artificiale, encoder mancante, inversione, reset e consegne duplicate/fuori ordine. Calcolare errore firmato, assoluto e denominatore valido solo per prove confrontabili; distanza netta lungo asse distinta da lunghezza della traiettoria. Con riferimento assente o unità incoerenti: UNKNOWN, non zero. Verificare che un aggiornamento della calibrazione non riscriva il dato storico; nuove stime derivate con provenienza. Criterio: nessun percorso confermato da soli comandi o encoder; nessuna ricevuta di consegna derivata dall'odometria; risultati indipendenti dall'ordine di arrivo a parità di eventi validi.

## Hardware
Rover con encoder o piattaforma didattica equivalente, 3–4 schede LoRa, 2 PC, metro e marcatori su percorso rettilineo chiuso. Misurare posizione di partenza e arrivo rispetto a un riferimento, ripetere su superfici ordinarie autorizzate con basse velocità, condizioni appaiate e supervisione; non provocare slittamenti pericolosi. Registrare configurazione, incertezza del riferimento e prove incomplete. Se Romeo non dispone di encoder, dichiarare variante open-loop o usare banco equivalente; non presumere compatibilità con ROS. Arresto locale indipendente, nessun controllo real-time o sicurezza delegati a LoRa. Nessuna misura eseguita.

## Privacy e sicurezza
Solo geometria di un banco, nessun percorso di persone, immagini di minori o coordinate domestiche. Log firmati, profili versionati, accessi limitati; nessun aggiornamento automatico della calibrazione operativa. Una differenza non identifica da sola la causa (slittamento vs raggio vs altri errori).

## Non duplicazione e fonti
UC-084 scambia mappe e pose graph, UC-215 verifica il dock e la consegna, UC-243 arbitra gare, UC-261 controlla missioni. UC-368 isola la validità metrologica dell'odometria con riferimento indipendente anche per un singolo rover; non è navigazione né valutazione di una gara.
- [ros2_control, diff_drive_controller (Jazzy)](https://control.ros.org/jazzy/doc/ros2_controllers/diff_drive_controller/doc/userdoc.html): distinzione fra odometria da feedback e open-loop; riferimento concettuale, non requisito di implementazione.
