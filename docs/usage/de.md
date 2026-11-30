# SmeggTuner: Bedienungsanleitung

SmeggTuner 1.4.9

[Bedienungsanleitung (smeggtuner.com)](https://smeggtuner.com/de/docs/)

1. [Erster Gebrauch](#erster-gebrauch)
2. [Der Tuning-Bildschirm](#der-tuning-bildschirm)
3. [Jede Schaltfläche in der Symbolleiste](#jede-schaltfläche-in-der-symbolleiste)
4. [Einstellungen](#einstellungen)
5. [Signalgenerator](#signalgenerator)
6. [WAV-Aufnahmen](#wav-aufnahmen)
7. [Soundkartenkalibrierung](#soundkartenkalibrierung)
8. [Tastatur und kleine Fenster](#tastatur-und-kleine-fenster)
9. [Wenn nichts erscheint](#wenn-nichts-erscheint)

Bewegen Sie den Mauszeiger über eine Schaltfläche und warten Sie einen Moment, um zu sehen, was sie bewirkt. Kein Klick erforderlich. Klicken Sie auf ein Bild, um es zu vergrößern. Eine farbige Schaltfläche ist ausgewählt; Eine blasse Schaltfläche ist im aktuellen Modus nicht verfügbar.

Dieses Handbuch und seine Bilder sind offline über **Hilfe** oder Info → Verwendung von SmeggTuner verfügbar. Über → Datenschutzerklärung erfahren Sie, wie die App mit Ihren Daten umgeht, auch ohne Internetverbindung.

Erlauben Sie unter Android den Zugriff auf das Mikrofon, wenn Sie dazu aufgefordert werden. Sie können eine WAV-Datei trotzdem analysieren, wenn Sie dies ablehnen. Die Audioaufnahme stoppt, wenn Sie die App verlassen. Auf einem Telefon zeigt der Tuner jeweils ein Diagramm an: Die Registerkarten darüber wechseln zwischen Eingang, Notizen und Spektrum. Das Ausgabevolumen befindet sich dort in **Einstellungen**, und **Hilfe** und **Über SmeggTuner** sind neben **Stimmen** und **Einstellungen** eigene Räume. Nur Desktop-Einstellungen, wie z. B. die Taskleiste, gelten nicht für Android.

## Erster Gebrauch

1. [Herunterladen und installieren](https://smeggtuner.com/de/#downloads) → Öffnen Sie **SmeggTuner** aus Ihrem Anwendungsmenü.
2. Schließen Sie Ihr Mikrofon an → öffnen Sie das Mikrofonmenü → wählen Sie es aus.
3. Wählen Sie für einen ersten Versuch ein Einrohrregister auf dem Akkordeon. Lassen Sie **Automatisch**, **Einzelton** und **Stimmzungen** 1 ausgewählt.
4. Klicken Sie auf das grüne **Messung mit Mikrofon starten**-Dreieck. Wenn Sie gefragt werden: **Jetzt kalibrieren** → etwa eine Minute warten → **Zurück** → **Messung mit Mikrofon starten** erneut.
5. Bleiben Sie die ersten Sekunden ruhig → spielen Sie eine Note gleichmäßig → lesen Sie die Nummer unter **Stimmzunge 1**. Ein negativer Wert bedeutet, dass die Note flach ist. Ein positiver Wert bedeutet, dass die Note scharf ist. Null bedeutet, dass die Note gestimmt ist.
6. Klicken Sie auf das **Stopp**-Quadrat, wenn Sie fertig sind.

Tremolo-Stimmzungen sind bewusst versetzt angeordnet. Sie müssen nicht alle Null anzeigen.

## Der Tuning-Bildschirm

In diesem Beispiel sind alle drei Akkordeonrohre ausgewählt, sodass jede Ergebniskarte sichtbar ist.

[![Alle Karten auf dem Tuning-Bildschirm sind mit A bis G gekennzeichnet](../../assets/screenshots/usage-de.png)](../../assets/screenshots/usage-de.png)

| Karte | Was es zeigt oder tut |
|---|---|
| A - Eingang | Der Ton erreicht das Mikrofon. In der Kopfzeile wird der Eingangspegel während des Betriebs angezeigt. **Signal zu stark** bedeutet, dass der Ton den Eingang überlastet; Bewegen Sie sich weiter weg oder verringern Sie den Eingangspegel. |
| B - Töne | Der Notenbereich. Klicken Sie auf eine Notiz, um sie manuell auszuwählen. Wenn Sie die Maus gedrückt halten, wird diese Note ebenfalls abgespielt, es sei denn, die Ausgabe ist stummgeschaltet. Ziehen bewegt sich zwischen Noten. **Automatisch** kehrt zur automatischen Erkennung zurück. Wenn Sie im Akkordmodus klicken, wird eine Note abgespielt, diese wird jedoch nicht fixiert. |
| C - Spektrum | Die Frequenzen im Ton. Spitzen helfen Ihnen, die Stimmzungen und ihre Obertöne zu erkennen. Dies ist eine Anzeige, keine Schaltfläche. |
| D – Notiz und A4 | Der Notenname, die Frequenz in Hz und der Status. **Messwert stabil** erscheint, wenn der Tuner einen stabilen Messwert hat. Klicken Sie auf die Nummer **A4**, geben Sie die Referenztonhöhe ein und drücken Sie **Enter**. Der Bereich beträgt 430-450 Hz; **Esc** bricht die Bearbeitung ab. Belassen Sie den Wert bei 440, es sei denn, Sie benötigen eine weitere Referenz. |
| E – Abweichungsskala | Zeigt an, wie weit der Ton von der ausgewählten Tonhöhe entfernt ist: links ist tiefer, rechts ist höher, die Mitte ist Null. |
| F - Stimmzunge 1 / Stimmzunge 2 / Stimmzunge 3 | Jede Karte zeigt die Abweichung des Schilfrohrs. Ein leeres oder **nicht erkannt**-Ergebnis ist nicht Null. Oktaven und Akkorde verändern, welche Klänge diese Karten darstellen. |
| F – Schlage 1 bis 2 | Die Schlaggeschwindigkeit zwischen der ersten und zweiten Stimmzunge. |
| F – Schlage 2 bis 3 | Die Schlaggeschwindigkeit zwischen der zweiten und dritten Stimmzunge. |
| G – Untere Leiste | App-Name, Version, Nachrichten, **Hilfe** und **Über SmeggTuner**. Eine Fehlermeldung erklärt hier eine fehlgeschlagene Aktion. |

In einem kleinen Fenster werden Eingabe/Notizen/Spektrum zu Registerkarten. Die Schaltfläche „Tuning-Controls“ öffnet die zusätzlichen Steuerelemente in der Symbolleiste. Die Links-/Rechts-Tasten neben den Ergebniskarten zeigen die anderen Ergebnisse an, wenn diese nicht alle passen.

## Jede Schaltfläche in der Symbolleiste

[![Vergrößerte Symbolleiste mit den Nummern aller Steuerelemente von 1 bis 22](../../assets/screenshots/usage-toolbar-de.png)](../../assets/screenshots/usage-toolbar-de.png)

| Nein. | Knopf oder Steuerelement | Was zu tun ist |
|---|---|---|
| 1 | Messung mit Mikrofon starten / Stopp | Grünes Dreieck: Hören Sie auf das Mikrofon. Quadrat: Hör auf zuzuhören. Verwenden Sie für eine WAV-Datei eine eigene Wiedergabetaste. |
| 2 | Mikrofon-/Dateimenü | Wählen Sie **Systemstandard**, ein benanntes Mikrofon, oder **Aufnahme analysieren…**, um eine WAV-Datei zu öffnen. **Geräteliste aktualisieren** sucht nach einem neu angeschlossenen Mikrofon. Halten Sie zunächst an, um die Eingabe zu ändern. |
| 3 | Uhr / Kalibrierung | Öffnen Sie die Soundkartenkalibrierung. Diese Erinnerung erscheint, wenn die Kalibrierung fehlt, unzuverlässig ist oder läuft. Sie können die Kalibrierung auch über die Einstellungen öffnen. |
| 4 | Automatisch | Lassen Sie die App die Note auswählen, die Sie spielen. |
| 5 | Pfeil nach links | Wählen Sie bei angehefteter Notiz die nächstniedrigere Notiz aus. |
| 6 | Notizname | Klicken Sie, um die aktuelle Notiz anzuheften. Klicken Sie erneut oder verwenden Sie **Automatisch**, um es freizugeben. |
| 7 | Pfeil nach rechts | Wählen Sie bei angehefteter Notiz die nächsthöhere Note aus. |
| 8 | Einzelton | Messen Sie einen Ton, während bis zu drei Stimmzungen gleichzeitig erklingen. |
| 9 | Oktaven | Messen Sie eine Note zusammen mit ihren oberen Oktaven. |
| 10 | Akkorde | Messen Sie einen dreistimmigen Akkord. Die Schaltflächen zum Anheften von Noten und zur Blattauswahl sind hier deaktiviert. |
| 11 | Schilf 1 | Fügen Sie das erste Blatt hinzu. In Oktaven ist dies die Grundnote und bleibt bestehen. |
| 12 | Schilf 2 | Fügen Sie das zweite Rohr hinzu. Fügen Sie in Oktaven die Note eine Oktave höher ein. |
| 13 | Schilf 3 | Fügen Sie das dritte Rohrblatt hinzu. Fügen Sie in „Oktaven“ die Note ein, die zwei Oktaven höher ist. Mindestens ein Rohrblatt muss unter „Einzelnote“ ausgewählt bleiben. |
| 14 | Sprecher | Schalten Sie den Ton der App stumm oder heben Sie die Stummschaltung auf: Referenztöne und WAV-Wiedergabe. Dadurch wird das Mikrofon nicht stummgeschaltet. |
| 15 | Lautstärkeregler | Ändern Sie, wie laut die App den Ton wiedergibt. Bewegen Sie den Mauszeiger, um den Prozentsatz anzuzeigen. Deaktivieren Sie zuerst die Stummschaltung, wenn der Schieberegler deaktiviert ist. |
| 16 | Wellensymbol | Öffnen oder schließen Sie den unten beschriebenen Signalgenerator. |
| 17 | Schneeflocke | Halten Sie jeden stabilen Messwert, bis die Notiz endet. Klicken Sie erneut, um dies zu deaktivieren. |
| 18 | Ohr | Lernen Sie noch einmal die Hintergrundgeräusche des Raumes kennen. Bleiben Sie etwa vier Sekunden lang ruhig. Verfügbar, während das Mikrofon läuft und noch nicht lernt. |
| 19 | Stimmen | Kehren Sie zum Tuning-Bildschirm zurück. |
| 20 | Einstellungen | Öffnen Sie die unten beschriebenen Einstellungen. |
| 21 | Hilfe | Zeigen Sie die integrierten Anweisungen und Tastaturkürzel an. Schließen Sie mit **X**. |
| 22 | Über SmeggTuner | Zeigen Sie die Version, die Offline-Nutzungsanleitung, die Datenschutzrichtlinie und die Lizenz an. Verwenden Sie den E-Mail-Link, um den technischen Support zu kontaktieren, oder Ko-fi, um eine Spende zu tätigen. Schließen Sie mit **X**. |

## Einstellungen

Änderungen werden automatisch gespeichert. Klicken Sie auf **Stimmen**, um zurückzukehren.

[![Die vier Einstellungsgruppen vergrößert: Mikrofon, Erkennung, Messwerte und Aussehen](../../assets/screenshots/usage-settings-de.png)](../../assets/screenshots/usage-settings-de.png)

| Gruppe | Kontrolle | Bedeutung |
|---|---|---|
| A - Mikrofon | Eingabegerät + Aktualisierungspfeil | Wählen Sie das Mikrofon; Aktualisieren Sie die Liste nach dem Anschließen. Stoppen Sie die Abstimmung, bevor Sie sie ändern. |
| A | Netzbrummen: Keines / 50 Hz / 60 Hz | Belassen Sie **Keine**, es sei denn, Sie hören ein Netzbrummen. Wählen Sie die entsprechende Frequenz, um sie zu filtern. Hören Sie mit dem Tuning auf, bevor Sie dies ändern. |
| A | Soundkartenkalibrierung: Öffnen | Zeigen Sie den Kalibrierungsbildschirm an, ohne eine Messung zu starten. |
| A | Kalibrieren / Abbrechen | Starten Sie die Kalibrierung oder brechen Sie eine laufende Kalibrierung ab. Der Text in der Nähe zeigt seinen Status an. |
| A | Automatischer Eingangspegel | Lassen Sie die App den Mikrofonpegel während der Messung anpassen, sofern das Gerät dies unterstützt. |
| B - Erkennung | Schnell / Ausgewogen / Stabil | **Schnell** folgt Änderungen schnell, wählt jedoch möglicherweise die falsche Note. **Ausgewogen** ist eine mittlere Einstellung. **Stabil** ändert Notizen langsamer. |
| B | Transponieren: Minus / Plus | Legen Sie fest, wie viele Halbtöne das Instrument über seinen Notennamen erklingt, von 0 bis 11. Wird im Einzelnotenmodus verwendet. Belassen Sie 0 für ein nicht transponiertes Instrument. |
| B | Messwerte bei manueller Tonwahl laufend anzeigen | Zeigt Aktualisierungen an, bevor die manuell ausgewählte Notiz gesperrt wird. |
| B | Kammerton sperren | Verhindern Sie Änderungen am Feld A4 auf dem Tuning-Bildschirm. |
| C - Messwerte | Toleranzen: Reed / Beat | Geben Sie ein, wie viel Abweichung Sie akzeptieren. Kleinere Zahlen bedeuten eine strengere Beurteilung. Diese Einstellungen verändern den Klang nicht. |
| C | Abweichungseinheit: Einheiten / Cent | Wählen Sie, wie die Blattabweichung angezeigt wird. Eine Einheit entspricht 0,06 % der Frequenz der Note; Ein Cent ist ein Hundertstel eines Halbtons. |
| C | Schwebungseinheit | Wählen Sie **Hz**, um die Schwebungsfrequenz in Hertz abzulesen. Die andere Schaltfläche zeigt die für die Blattabweichung ausgewählte Einheit an. |
| C | Tonnamen | Wählen Sie internationale B-, deutsche **H**-, Do Re Mi- oder polnische C Cis D... H-Namen. |
| D - Aussehen | Thema: System / Hell / Dunkel | Folgen Sie dem Desktop-Design oder wählen Sie einen hellen oder dunklen Bildschirm. |
| D | Akzent: Desktop / Benutzerdefiniert | Folgen Sie der Desktop-Farbe oder wählen Sie Ihre eigene. Klicken Sie unter **Benutzerdefiniert** auf das Farbquadrat, um die Auswahl zu öffnen. Wählen Sie eine Farbe → **Annehmen**. **Abbrechen** oder **X** verwirft die Auswahl. |
| D | Farbauswahl | Klicken Sie auf ein voreingestelltes Quadrat, geben Sie einen Farbcode in #rrggbb ein oder ziehen Sie **Farbton** (Farbe), **Sättigung** (Farbstärke) und **Helligkeit** (Helligkeit). Das Vorschauquadrat zeigt Ihre Auswahl. **Annehmen** wendet es an; Abbrechen / X verwirft es. |
| D | Sprache | Wählen Sie die Anzeigesprache aus der Liste. |
| D | Beim Schließen in den Infobereich minimieren | Durch das Schließen des Fensters wird die App neben der Desktop-Uhr ausgeführt. Klicken Sie auf das Taskleistensymbol, um es auszublenden/anzuzeigen. Das Tray-Menü verfügt über **Anzeigen** und **Beenden**. |

## Signalgenerator

Klicken Sie auf die Symbolleistenschaltfläche 16, um sie zu öffnen. Zum Vergleich nach Gehör wird ein Referenzton abgespielt. Klicken Sie erneut auf 16, um zu den Messwerten zurückzukehren.

[![Signalgenerator mit sechs markierten Steuergruppen](../../assets/screenshots/usage-signal-de.png)](../../assets/screenshots/usage-signal-de.png)

| Nein. | Kontrolle | Was es bewirkt |
|---|---|---|
| 1 | Links-/Rechtspfeile und Hinweis | Wählen Sie eine tiefere oder höhere Note. Die Note und die Frequenzen darunter zeigen, was gespielt wird. Die Kopfzeile zeigt die A4-Referenz. |
| 2 | Minus / Zahl / Plus | Stellen Sie den Versatz jedes Tons in Cent ein. Minus senkt ihn um einen Cent; plus erhöht es. Sie können die Nummer auch eingeben und die Eingabetaste drücken. Bereich: -100 bis +100. **Esc** bricht die Eingabe ab. |
| 3 | X neben einem Ton | Entfernen Sie diesen Ton. Der letzte Ton kann nicht entfernt werden. |
| 4 | Ton hinzufügen | Fügen Sie einen weiteren Sound hinzu, bis zu vier zusammen. Jeder erhält seinen eigenen Offset. |
| 5 | Sinus / Zungenklang | **Sinus** spielt einen reinen Ton. **Zungenklang** fügt Obertöne hinzu, um ein Rohrblatt zu imitieren. |
| 6 | Wiedergeben / Stopp | Starten oder stoppen Sie den Referenzton. Wenn keine Note ausgewählt ist, wartet Play auf die erste erkannte Note. Während der Ton ertönt, pausiert die Mikrofonmessung. |

Auch dieser Ton wird über den oberen Lautsprecher und den Lautstärkeregler gesteuert. Die **Eingang**-Karte bleibt über dem Generator.

## WAV-Aufnahmen

Mikrofonmenü 2 → **Aufnahme analysieren…** → WAV-Datei auswählen → **Öffnen**. **Abbrechen** lässt die aktuelle Eingabe unverändert. Die Karteikarte ersetzt **Eingang**.

[![WAV-Wiedergabetasten und die Wellenform mit nummerierten Bedienelementen](../../assets/screenshots/usage-file-de.png)](../../assets/screenshots/usage-file-de.png)

| Nein. | Kontrolle | Was es bewirkt |
|---|---|---|
| 1 | Wiedergeben / Pause | Spielen Sie die Aufnahme ab und messen Sie sie. an der aktuellen Position pausieren. |
| 2 | Stopp | Stoppen Sie und kehren Sie zum Anfang des ausgewählten Teils zurück. |
| 3 | Zum Starten springen | Zum Anfang des ausgewählten Teils springen. |
| 4 | Zum Ende springen | Springe zum Ende. |
| 5 | Schleife | Wiederholen Sie den ausgewählten Teil oder die gesamte Datei, wenn nichts ausgewählt ist. |
| 6 | Lupe minus | Zoomen Sie heraus, um mehr von der Aufnahme zu sehen. |
| 7 | Lupe plus | Zoomen Sie hinein, um einen kleineren Teil im Detail zu sehen. |
| 8 | Erweitern Sie die Pfeile | Gesamte Aufnahme anzeigen. |
| 9 | Klare Auswahl | Wählen Sie die gesamte Aufnahme erneut aus. |
| A | Wellenform und Zeitleiste | Klicken Sie, um die Wiedergabeposition zu verschieben. Ziehen Sie über die Wellenform, um einen Teil auszuwählen. Ziehen Sie den Abspielkopf oder die Zeitleiste, um sich durch den Sound zu bewegen. Mausrad zoomt; Umschalt + Rad verschiebt die Ansicht seitwärts. |
| B | Unterer Übersichtsstreifen | Klicken oder ziehen Sie, um das sichtbare Fenster durch die Aufnahme zu verschieben. |
| - | Dateiname und Zeitzähler | In der Kopfzeile werden der Dateiname, die aktuelle Position und die Gesamtdauer angezeigt. |

Verwenden Sie den oberen Lautsprecher und den Lautstärkeregler für die Tonwiedergabe. In einem kleinen Fenster befinden sich die zusätzlichen Steuerelemente der Datei unter der Schaltfläche „Tuning-Steuerelemente“. Um zum Live-Tuning zurückzukehren: Stoppen Sie die Wiedergabe → Mikrofonmenü → Wählen Sie Ihr Mikrofon → **Messung mit Mikrofon starten**.

## Soundkartenkalibrierung

Öffnen Sie die Uhr-Taste 3 oder Einstellungen → Soundkartenkalibrierung → Öffnen. Es korrigiert das Timing der Soundkarte, separat für jedes Mikrofon. Es muss keine Note gespielt werden.

[![Kalibrierungsstufen, Status, Messungen und Aktionsschaltflächen](../../assets/screenshots/usage-calibration-de.png)](../../assets/screenshots/usage-calibration-de.png)

| Nein. | Bereich oder Kontrolle | Was es bedeutet |
|---|---|---|
| 1 | Aufwärmen → Messen → Fertig | Die aktuelle Phase. Während der Messung erscheint eine Fortschrittsanzeige. |
| 2 | Status und Ergebnis | Gibt an, ob die Kalibrierung fehlt, läuft, erfolgreich oder unzuverlässig ist. Folgen Sie der Meldung, wenn Sie zu einem erneuten Versuch aufgefordert werden. |
| 3 | Uhrenfiguren und Grafik | Taktversatz: gemessener Zeitfehler. Stabilität: wie sehr sie variiert. Abtastrate: Audio-Samples pro Sekunde. Verstrichen: aufgewendete Zeit. Aussetzer: fehlende Audioblöcke. Dies sind Messwerte, keine Einstellungen. |
| 4 | Zurück / Abbrechen | Rückkehr zum vorherigen Bildschirm; Während der Messung bricht diese Taste die Kalibrierung ab. |
| 5 | Kalibrieren / Erneut kalibrieren | Starten Sie eine Messung oder wiederholen Sie sie. Warten Sie, bis der Vorgang abgeschlossen ist, normalerweise etwa eine Minute. |

Beim ersten Start öffnet sich **Jetzt kalibrieren** und startet diesen Vorgang. **Ohne Korrektur fortfahren** beginnt mit der Optimierung ohne diese Korrektur. Kehren Sie nach der Kalibrierung zu Tune zurück und drücken Sie Start.

## Tastatur und kleine Fenster

| Wo | Schlüssel | Aktion |
|---|---|---|
| Hauptbildschirme | 1 / 2 | Tune / Einstellungen. Mit diesen Tasten wird die Anzahl der Zungen nicht ausgewählt. |
| Tuner | A | Automatische/manuelle Notenauswahl umschalten. |
| Angepinnte Notiz | Links/Rechts oder Komma/Punkt | Vorherige/nächste Notiz. |
| Tuner | **H**; **Space** mit Mikrofoneingang | Halten Sie die Taste gedrückt. |
| Signalgenerator | **Space**; Links rechts; Runter / Rauf | Abspielen/Stoppen; einen Halbton ändern; eine Oktave ändern. |
| WAV-Datei | **Space**, **Home** / **End**, **L**, **M** | Wiedergabe/Pause, ausgewählter Start/Ende, Schleife, Stummschaltung. |
| WAV-Datei | + / -, **F**, **S** | Vergrößern/verkleinern, gesamte Datei anpassen, ausgewählten Teil anpassen. |

Verknüpfungen übernehmen nicht die Kontrolle, während Sie in ein Feld tippen oder einen geöffneten Dialog verwenden. Verwenden Sie in einem kleinen Fenster die Registerkarten Eingabe / Notizen / Spektrum, das Menü mit zusätzlichen Steuerelementen in der Symbolleiste und die Pfeile neben den Ergebniskarten.

## Wenn nichts erscheint

Stopp → Mikrofon überprüfen → Start. Bleiben Sie ruhig, während die App die Raumgeräusche lernt, und halten Sie dann eine Note ruhig. **Zu leise** bedeutet, dass nicht genug Ton gehört werden kann. **Signal unzuverlässig** bedeutet, dass die Eingabe nicht zuverlässig ist. Nach dem Anhalten, Ändern des Modus oder Auswählen einer Note wird häufig ein graues Steuerelement verfügbar. Bewegen Sie den Mauszeiger aus dem Grund darüber.

Wenn ein Fehlerberichtsfenster geöffnet wird, beschreiben die Meldung und Details den Fehler. Die verfügbaren Schaltflächen sind:

| Knopf | Aktion |
|---|---|
| Bericht kopieren / Bericht speichern | Kopieren Sie den Bericht oder speichern Sie ihn in einer Datei. |
| E-Mail-Bericht / Protokolldatei anzeigen | Öffnen Sie Ihre E-Mail-Anwendung mit dem Bericht oder öffnen Sie die Protokolldatei. |
| Warten / schließen und melden | Geben Sie einer nicht reagierenden App mehr Zeit oder schließen Sie sie und bereiten Sie ihren Bericht vor. |
| Schließen / Neu starten | Schließen Sie das Berichtsfenster oder versuchen Sie erneut, die App zu starten. |
