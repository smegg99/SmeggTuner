# SmeggTuner: Guida all’uso

SmeggTuner 1.4.9

[Guida all’uso (smeggtuner.com)](https://smeggtuner.com/it/docs/)

1. [Primo utilizzo](#primo-utilizzo)
2. [La schermata di sintonizzazione](#la-schermata-di-sintonizzazione)
3. [Ogni pulsante della barra degli strumenti](#ogni-pulsante-della-barra-degli-strumenti)
4. [Impostazioni](#impostazioni)
5. [Generatore di segnale](#generatore-di-segnale)
6. [Registrazioni WAV](#registrazioni-wav)
7. [Calibrazione della scheda audio](#calibrazione-della-scheda-audio)
8. [Tastiera e piccole finestre](#tastiera-e-piccole-finestre)
9. [Se non appare nulla](#se-non-appare-nulla)

Passa il mouse sopra un pulsante e attendi un momento per vedere cosa fa. Nessun clic necessario. Fare clic su un'immagine per ingrandirla. È selezionato un pulsante colorato; un pulsante pallido non è disponibile nella modalità corrente.

Questa guida e le sue immagini sono disponibili offline tramite **Aiuto** o Informazioni → Come utilizzare SmeggTuner. Informazioni → L'informativa sulla privacy spiega come l'app gestisce i tuoi dati, anche senza una connessione Internet.

Su Android, consenti l'accesso al microfono quando richiesto. Puoi comunque analizzare un file WAV se rifiuti. L'acquisizione dell'audio si interrompe quando esci dall'app. Su un telefono, il sintonizzatore mostra una trama alla volta: le schede sopra di esso alternano tra Ingresso, Note e Spettro. Il volume di output è lì in **Impostazioni**, e **Aiuto** e **Informazioni** sono stanze a sé stanti accanto a **Accorda** e **Impostazioni**. Le impostazioni solo desktop, come la barra delle applicazioni, non si applicano su Android.

## Primo utilizzo

1. [Scarica e installa](https://smeggtuner.com/it/#downloads) → apri **SmeggTuner** dal menu delle applicazioni.
2. Collega il microfono → apri il menu del microfono → sceglilo.
3. Per un primo tentativo, scegli un registro ad ancia singola sulla fisarmonica. Lasciare selezionati **Auto**, **Nota singola** e **Ance** 1.
4. Fare clic sul triangolo verde **Avvia la misura dal microfono**. Se richiesto: **Calibra ora** → attendere circa un minuto → **Indietro** → di nuovo **Avvia la misura dal microfono**.
5. Rimani in silenzio per i primi secondi → suona una nota in modo costante → leggi il numero sotto **Ancia 1**. Una lettura negativa significa che la nota è piatta. Una lettura positiva significa che la nota è acuta. Zero significa che la nota è accordata.
6. Al termine, fare clic sul quadrato **Ferma**.

Le ance del tremolo sono deliberatamente sfalsate. Non è necessario che tutti leggano zero.

## La schermata di sintonizzazione

In questo esempio sono selezionate tutte e tre le ance della fisarmonica, quindi ogni scheda dei risultati è visibile.

[![Tutte le carte nella schermata di sintonizzazione, contrassegnate da A a G](../../assets/screenshots/usage-it.png)](../../assets/screenshots/usage-it.png)

| Carta | Cosa mostra o fa |
|---|---|
| A - Ingresso | Il suono raggiunge il microfono. La sua intestazione mostra il livello di ingresso durante l'esecuzione. **Segnale troppo forte** significa che il suono sta sovraccaricando l'ingresso; allontanarsi o abbassare il livello di ingresso. |
| B - Note | L'intervallo di note. Fare clic su una nota per sceglierla manualmente. Anche tenendo premuto il mouse viene riprodotta quella nota a meno che l'output non sia disattivato; trascinando si sposta tra le note. L'**Auto** ritorna al rilevamento automatico. In modalità Accordi, facendo clic viene riprodotta una nota ma non la si blocca. |
| C - Spettro | Le frequenze nel suono. I picchi ti aiutano a vedere le ance e le loro sfumature. Questo è un display, non un pulsante. |
| D - Nota e A4 | Il nome della nota, la frequenza in Hz e lo stato. **Stabile** appare quando il sintonizzatore ha una lettura stabile. Fare clic sul numero **A4**, digitare la tonalità di riferimento e premere **Enter**. La gamma è 430-450 Hz; **Esc** annulla la modifica. Lascialo a 440 a meno che non ti serva un altro riferimento. |
| E - Scala della deviazione | Mostra la distanza del suono dall'altezza selezionata: a sinistra è più basso, a destra è più alto, al centro è zero. |
| F - Ancia 1 / Ancia 2 / Ancia 3 | Ogni carta mostra la deviazione dell'ancia. Un risultato vuoto o **non rilevata** non è zero. Le ottave e gli accordi cambiano i suoni rappresentati da queste carte. |
| F - Batti 1 a 2 | La velocità del battito tra la prima e la seconda ancia. |
| F – Batti da 2 a 3 | La velocità del battito tra la seconda e la terza ancia. |
| G - Barra inferiore | Nome dell'app, versione, messaggi, **Aiuto** e **Informazioni**. Un messaggio di errore qui spiega un'azione non riuscita. |

In una piccola finestra, Ingresso / Note / Spettro diventano schede. Il pulsante dei controlli di ottimizzazione apre i controlli aggiuntivi della barra degli strumenti. I pulsanti sinistra/destra accanto alle schede dei risultati mostrano gli altri risultati quando non rientrano tutti.

## Ogni pulsante della barra degli strumenti

[![Barra degli strumenti ingrandita con ogni controllo numerato da 1 a 22](../../assets/screenshots/usage-toolbar-it.png)](../../assets/screenshots/usage-toolbar-it.png)

| No. | Pulsante o controllo | Cosa fare |
|---|---|---|
| 1 | Avvia la misura dal microfono / Ferma | Triangolo verde: ascolta il microfono. Quadrato: smetti di ascoltare. Per un file WAV, utilizzare il relativo pulsante Riproduci. |
| 2 | Menu microfono/file | Scegli **Microfono predefinito di sistema**, un microfono con nome o **Analizza registrazione…** per aprire un file WAV. **Aggiorna l'elenco dei dispositivi** cerca un microfono appena collegato. Fermarsi prima per modificare l'input. |
| 3 | Orologio/calibrazione | Apri la calibrazione della scheda audio. Questo promemoria viene visualizzato quando la calibrazione è mancante, inaffidabile o in esecuzione. Puoi anche aprire la calibrazione da Impostazioni. |
| 4 | Auto | Lascia che sia l'app a scegliere la nota che stai suonando. |
| 5 | Freccia sinistra | Con una nota appuntata, scegli la nota successiva più bassa. |
| 6 | Nome della nota | Fare clic per appuntare la nota corrente. Fare di nuovo clic o utilizzare **Auto** per rilasciarlo. |
| 7 | Freccia destra | Con una nota appuntata, scegli la nota successiva più alta. |
| 8 | Nota singola | Misura una nota facendo suonare insieme fino a tre ance. |
| 9 | Ottave | Misura una nota insieme alle sue ottave superiori. |
| 10 | Accordi | Misura un accordo di tre note. Nota: i pulsanti di blocco e selezione dell'ancia sono disabilitati qui. |
| 11 | Ance 1 | Includi la prima ancia. In Ottave, questa è la nota di base e rimane attiva. |
| 12 | Canne 2 | Includi la seconda ancia. In Ottave, includi la nota un'ottava più alta. |
| 13 | Canne 3 | Includi la terza ancia. In Ottave, includi la nota due ottave più alte. Almeno un'ancia deve rimanere selezionata in Nota singola. |
| 14 | Altoparlante | Disattiva o riattiva l'audio dell'app: toni di riferimento e riproduzione WAV. Ciò non disattiva il microfono. |
| 15 | Cursore del volume | Modifica il volume di riproduzione del suono dell'app. Passa il mouse per vedere la percentuale. Riattiva prima l'audio se il dispositivo di scorrimento è disabilitato. |
| 16 | Simbolo dell'onda | Aprire o chiudere il generatore di segnale descritto di seguito. |
| 17 | Fiocco di neve | Mantieni ciascuna lettura stabile fino alla fine della nota. Fare di nuovo clic per disattivarlo. |
| 18 | Orecchio | Impara di nuovo il rumore di fondo della stanza. Rimani in silenzio per circa quattro secondi. Disponibile mentre il microfono è in funzione e non è già in fase di apprendimento. |
| 19 | Accorda | Ritorna alla schermata di sintonizzazione. |
| 20 | Impostazioni | Aprire le impostazioni descritte di seguito. |
| 21 | Aiuto | Mostra le istruzioni integrate e le scorciatoie da tastiera. Chiudere con **X**. |
| 22 | Informazioni | Mostra la versione, la guida all'utilizzo offline, l'informativa sulla privacy e la licenza. Utilizza il collegamento e-mail per contattare il supporto tecnico o Ko-fi per effettuare una donazione. Chiudere con **X**. |

## Impostazioni

Le modifiche vengono salvate automaticamente. Fare clic su **Accorda** per tornare.

[![Ampliati i quattro gruppi di impostazioni: microfono, rilevamento, letture e aspetto](../../assets/screenshots/usage-settings-it.png)](../../assets/screenshots/usage-settings-it.png)

| Gruppo | Controllo | Significato |
|---|---|---|
| A - Microfono | Dispositivo di input + freccia di aggiornamento | Scegli il microfono; aggiorna l'elenco dopo averne collegato uno. Interrompi l'ottimizzazione prima di modificarlo. |
| A | Ronzio di rete: Nessuno / 50 Hz / 60 Hz | Lasciare **Nessuno** a meno che non si senta un ronzio di rete. Scegli la frequenza appropriata per filtrarla. Smetti di sintonizzare prima di cambiarlo. |
| A | Calibrazione della scheda audio: aperta | Mostra la schermata di calibrazione senza avviare una misurazione. |
| A | Calibra / Annulla | Avviare la calibrazione o annullarne una in esecuzione. Il testo vicino ne mostra lo stato. |
| A | Volume di ingresso automatico | Lascia che l'app regoli il livello del microfono durante la misurazione, se il dispositivo lo supporta. |
| B - Rilevamento | Rapido / Bilanciato / Stabile | **Rapido** segue rapidamente le modifiche ma potrebbe scegliere la nota sbagliata. **Bilanciato** è un'impostazione intermedia. **Stabile** cambia le note più lentamente. |
| B | Trasposizione: meno/più | Imposta quanti semitoni suona lo strumento sopra i nomi delle note, da 0 a 11. Utilizzato in modalità Nota singola. Lascia 0 per uno strumento non trasposto. |
| B | Misura continua con nota selezionata | Mostra gli aggiornamenti prima che la nota scelta manualmente venga bloccata. |
| B | Blocca la frequenza del La4 | Impedisce modifiche al campo A4 nella schermata di sintonizzazione. |
| C - Misurazioni | Tolleranze: Ancia/Battito | Digita la quantità di deviazione che accetti. Numeri più piccoli significano un giudizio più severo. Queste impostazioni non modificano il suono. |
| C | Unità di deviazione: Unità / Centesimi | Scegli come viene visualizzata la deviazione dell'ancia. Un'unità rappresenta lo 0,06% della frequenza della banconota; un centesimo è un centesimo di semitono. |
| C | Unità dei battimenti | Scegli **Hz** per leggere la frequenza del battito in hertz. L'altro pulsante mostra l'unità selezionata per la deviazione dell'ancia. |
| C | Nomi delle note | Scegli i nomi internazionali B, tedeschi **H**, Do Re Mi o polacchi C Cis D... H. |
| D - Aspetto | Tema: Sistema/Luce/Scuro | Segui il tema del desktop o scegli uno schermo chiaro o scuro. |
| D | Accento: desktop/personalizzato | Segui il colore del desktop o scegli il tuo. In **Personalizzato**, fai clic sul quadrato del colore per aprire il selettore. Scegli un colore → **Accetta**. **Annulla** o **X** scarta la scelta. |
| D | Selettore colore | Fai clic su un quadrato preimpostato, digita un codice colore in #rrggbb o trascina **Tonalità** (colore), **Saturazione** (intensità del colore) e **Valore** (luminosità). Il riquadro di anteprima mostra la tua scelta. L'**Accetta** lo applica; Annulla / X lo scarta. |
| D | Lingua | Scegli la lingua di visualizzazione dall'elenco. |
| D | Riduci nell'area di notifica alla chiusura | Chiudendo la finestra l'app resta in esecuzione accanto all'orologio del desktop. Fare clic sull'icona nella barra delle applicazioni per nasconderlo/mostrarlo; il menu del vassoio ha **Mostra** e **Esci**. |

## Generatore di segnale

Fare clic sul pulsante 16 della barra degli strumenti per aprirlo. Riproduce un suono di riferimento per il confronto a orecchio. Fare nuovamente clic su 16 per tornare alle letture.

[![Generatore di segnali con i suoi sei gruppi di controlli contrassegnati](../../assets/screenshots/usage-signal-it.png)](../../assets/screenshots/usage-signal-it.png)

| No. | Controllo | Cosa fa |
|---|---|---|
| 1 | Frecce sinistra/destra e nota | Scegli una nota più bassa o più alta. La nota e le frequenze sottostanti mostrano cosa verrà riprodotto. L'intestazione mostra il riferimento A4. |
| 2 | Meno/numero/più | Imposta l'offset di ciascun tono in centesimi. Meno lo abbassa di un centesimo; inoltre lo aumenta. È anche possibile digitare il numero e premere Invio. Intervallo: da -100 a +100. **Esc** annulla la digitazione. |
| 3 | X accanto a un tono | Togli quel tono. L'ultimo tono non può essere rimosso. |
| 4 | Aggiungi un suono | Aggiungi un altro suono, fino a quattro insieme. Ognuno ottiene il proprio offset. |
| 5 | Sinusoidale / Timbro d’ancia | **Sinusoidale** riproduce un tono puro. **Timbro d’ancia** aggiunge sfumature per imitare un'ancia. |
| 6 | Riproduci / Ferma | Avvia o interrompe il suono di riferimento. Senza alcuna nota scelta, Play attende la prima nota rilevata. Mentre viene emesso il segnale acustico, la misurazione del microfono viene messa in pausa. |

Anche l'altoparlante superiore e il cursore del volume controllano questo suono. La scheda **Ingresso** rimane sopra il generatore.

## Registrazioni WAV

Menu microfono 2 → **Analizza registrazione…** → seleziona un file WAV → **Apri**. **Annulla** lascia invariato l'ingresso corrente. La scheda sostituisce **Ingresso**.

[![Pulsanti di riproduzione WAV e forma d'onda con controlli numerati](../../assets/screenshots/usage-file-it.png)](../../assets/screenshots/usage-file-it.png)

| No. | Controllo | Cosa fa |
|---|---|---|
| 1 | Riproduci / Pausa | Riproduci e misura la registrazione; fare una pausa nella posizione corrente. |
| 2 | Ferma | Interrompe e torna all'inizio della parte selezionata. |
| 3 | Salta per iniziare | Salta all'inizio della parte selezionata. |
| 4 | Salta alla fine | Vai alla fine. |
| 5 | Ciclo | Ripete la parte selezionata o l'intero file se non è selezionato nulla. |
| 6 | Lente d'ingrandimento meno | Riduci lo zoom per vedere più parti della registrazione. |
| 7 | Lente d'ingrandimento più | Ingrandisci per vedere una parte più piccola in dettaglio. |
| 8 | Espandi le frecce | Mostra l'intera registrazione. |
| 9 | Cancella selezione | Seleziona di nuovo l'intera registrazione. |
| A | Forma d'onda e linea temporale | Fare clic per spostare la posizione di riproduzione. Trascinare sulla forma d'onda per selezionare una parte. Trascina la testina di riproduzione o la linea temporale per spostarti nel suono. La rotellina del mouse esegue lo zoom; Shift + rotella sposta la vista lateralmente. |
| B | Striscia panoramica inferiore | Fare clic o trascinare per spostare la finestra visibile nella registrazione. |
| - | Nome del file e contatore del tempo | L'intestazione mostra il nome del file, la posizione corrente e la durata totale. |

Utilizza l'altoparlante superiore e il cursore del volume per riprodurre l'audio. In una piccola finestra, i controlli extra del file si trovano sotto il pulsante dei controlli di ottimizzazione. Per tornare alla sintonizzazione dal vivo: interrompi la riproduzione → menu del microfono → scegli il tuo microfono → **Avvia la misura dal microfono**.

## Calibrazione della scheda audio

Aprire il pulsante dell'orologio 3 oppure Impostazioni → Calibrazione scheda audio → Apri. Corregge i tempi della scheda audio, separatamente per ciascun microfono. Non è necessario suonare alcuna nota.

[![Fasi di calibrazione, stato, misurazioni e pulsanti di azione](../../assets/screenshots/usage-calibration-it.png)](../../assets/screenshots/usage-calibration-it.png)

| No. | Area o controllo | Cosa significa |
|---|---|---|
| 1 | Riscaldamento → Misura → Fatto | La fase attuale. Durante la misurazione viene visualizzato un indicatore di avanzamento. |
| 2 | Stato e risultato | Indica se la calibrazione è mancante, in esecuzione, riuscita o inaffidabile. Segui il messaggio se ti chiede di riprovare. |
| 3 | Figure e grafico dell'orologio | Offset orologio: errore temporale misurato. Stabilità: quanto varia. Frequenza di campionamento: campioni audio al secondo. Trascorso: tempo trascorso. Abbandoni: blocchi audio mancanti. Queste sono letture, non impostazioni. |
| 4 | Indietro / Annulla | Ritorna alla schermata precedente; durante la misurazione, questo pulsante annulla la calibrazione. |
| 5 | Calibra / Calibra di nuovo | Avviare una misurazione o ripeterla. Attendi fino al termine, di solito circa un minuto. |

Al primo avvio, **Calibra ora** si apre e avvia questo processo. L'**Continua senza correzione** inizia l'ottimizzazione senza tale correzione. Dopo la calibrazione, tornare a Tune e premere Start.

## Tastiera e piccole finestre

| Dove | Chiavi | Azione |
|---|---|---|
| Schermate principali | 1 / 2 | Sintonizzazione/Impostazioni. Questi tasti non selezionano il conteggio delle ance. |
| Sintonizzatore | A | Cambia la selezione delle note automatica/manuale. |
| Nota appuntata | Sinistra/Destra o virgola/punto | Nota precedente/successiva. |
| Sintonizzatore | **H**; **Space** con ingresso microfono | Attiva/disattiva la sospensione. |
| Generatore di segnale | **Space**; Sinistra/Destra; Giù/Su | Riproduci/interrompi; cambiare un semitono; cambiare un'ottava. |
| WAV | **Space**, **Home** / **End**, **L**, **M** | Riproduci/pausa, inizio/fine selezionato, loop, mute. |
| WAV | + / -, **F**, **S** | Ingrandisci/riduci, adatta l'intero file, adatta la parte selezionata. |

Le scorciatoie non hanno effetto durante la digitazione in un campo o l'utilizzo di una finestra di dialogo aperta. In una piccola finestra, utilizza le schede Ingresso/Note/Spettro, il menu di controlli extra della barra degli strumenti e le frecce accanto alle schede dei risultati.

## Se non appare nulla

Interrompi → controlla il microfono → Avvia. Resta in silenzio mentre l'app rileva il rumore della stanza, quindi tieni premuta una nota con fermezza. **Troppo debole** significa che non è possibile sentire abbastanza suoni. **Segnale inaffidabile** significa che l'input non è affidabile. Un controllo grigio diventa spesso disponibile dopo l'interruzione, il cambio di modalità o la selezione di una nota; passa il mouse sopra per il motivo.

Se si apre una finestra di segnalazione errori, il messaggio e i dettagli descrivono l'errore. I pulsanti disponibili sono:

| Pulsante | Azione |
|---|---|
| Copia segnalazione / Salva segnalazione | Copia il report o salvalo in un file. |
| Rapporto via e-mail/Mostra file di registro | Apri l'applicazione di posta elettronica con il rapporto oppure apri il file di registro. |
| Attendi/Chiudi e segnala | Concedi più tempo a un'app che non risponde oppure chiudila e prepara il relativo report. |
| Chiudi / Riavvia | Chiudi la finestra del report o prova ad avviare nuovamente l'app. |
