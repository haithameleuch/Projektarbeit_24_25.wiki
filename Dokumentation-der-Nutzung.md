## Spielstart

Nach dem Programmstart erscheint der Startbildschirm mit den drei Schaltflächen Start, Laden und Beenden.

Start beginnt eine neue Runde. Dabei wird ein zufälliger Seed erzeugt. Dieser Seed steuert die komplette prozedurale Erstellung des Levels. Er legt die Grundfläche, die Verteilung der Räume und ihre Verbindungen fest. Er bestimmt außerdem, welche Items erscheinen, welche Glyphen im Rätsel verwendet werden und welche Zahlen Fragen im Digit-Minispiel gestellt werden. Zusätzlich wählt er eine Skybox und eine Bodenvariante aus und streut Umgebungselemente wie Gras, Büsche, Bäume und Felsen im Spielbereich. Auch die Zusammensetzung der Gegner in Gegner-Räumen sowie die Auswahl des Bosses werden vom Seed beeinflusst. Nach der Generierung wechselt das Spiel in die Dungeon-Szene. Der Spieler spawnt im Startraum. Die Spielerwerte Gesundheit, Schaden und Bewegungsgeschwindigkeit starten in ihrem Standardzustand für eine neue Runde.

Laden lädt einen vorhandenen Spielstand und wechselt in die Dungeon-Szene. Dabei werden Ebene und Seed, die besuchten Räume inklusive aktuellem Aufenthaltsraum, Tür Zustände inklusive Boss-Tür, der Zustand der zerstörbaren Wände, die Position und Blickrichtung des Spielers, die Kameraausrichtung sowie Inventar, Ausrüstung und die aktuellen Spielerwerte wiederhergestellt. Ist kein gültiger Speicherstand vorhanden, bleibt man im Startmenü.

Beenden beendet das Spiel direkt aus dem Startbildschirm.

![image_alt](https://github.com/haithameleuch/Projektarbeit_24_25/blob/development/Projektarbeit/Images/StartScreen.png?raw=true)

## Steuerung

| Aktion                                                   | Taste            |
|----------------------------------------------------------|------------------|
| Bewegen                                                  | W A S D          |
| Umschauen                                                | Maus bewegen     |
| Schießen                                                 | Leertaste        |
| Inventar öffnen oder schließen                           | I                |
| Im Inventar ausgewähltes Item benutzen oder ausrüsten    | E                |
| Im Inventar ausgewähltes Item entfernen                  | O                |
| Karte ein oder aus                                       | M                |
| Pause-Menü öffnen oder schließen                         | P                |
| Minispielansicht betreten am Zeichenboard                | G                |
| Minispielansicht verlassen zurück zur First Person Ansicht | Tab            |
| Auf dem Zeichenboard zeichnen                            | Linke Maustaste halten |
| Zeichen auf dem Zeichenboard auswerten                   | Rechte Maustaste |
| Zeichenfläche leeren                                     | C                |
| Spitzhacken Schlag an brüchiger Wand ausführen           | Rechte Maustaste |

### **Inventar**

Das Inventar lässt sich mit der Taste “I” öffnen und schließen, dabei wird die Zeit im Spiel angehalten, sodass keine Interaktion in der Spielwelt möglich ist, sondern nur im Inventar. Der Mauszeiger wird sichtbar und kann frei bewegt werden. Beim Schließen wird der Mauszeiger wieder gesperrt und das Spiel läuft weiter. Bei geöffneten Inventar zeigt sich folgendes Bild

![image_alt](https://github.com/haithameleuch/Projektarbeit_24_25/blob/development/Projektarbeit/Images/Inventory.png?raw=true)

In dieser Ansicht ist es möglich, durch Linksklick einen der Slots zu markieren und dann mit “E” ein Item zu benutzen oder mit “O” ein Item aus dem Inventar zu entfernen, falls ein Item vorhanden ist. Das Verwenden der Items wird so durchgeführt, dass das Inventar die “Use”-Methode des ausgewählten Items aufruft. Das Entfernen der Items löscht ein Item aus dem Item Slot, sollte der Slot danach leer sein, wird er zurück auf “NULL” gesetzt. 

### **Karte**

Die Karte wird mit M ein- und ausgeschaltet. Sie zeigt den Dungeon als Graph aus kleinen Quadraten, nicht als Innenraumansicht. Jedes Quadrat steht für einen Raum. Besuchte Räume sind klar dargestellt und tragen eine Beschriftung mit ihrem Typ, zum Beispiel Start, Normal, Item, MiniGame oder Boss. Unbesuchte Räume sind ausgegraut. Linien zwischen Quadraten zeigen die möglichen Verbindungen zu Nachbarräumen. Das aktuell belegte Quadrat enthält einen Pfeil, der die Blickrichtung des Spielers anzeigt. Das Spiel läuft während der Kartenansicht weiter. Im Pause-Menü und bei Game Over ist die Karte nicht verfügbar.

![image_alt](https://github.com/haithameleuch/Projektarbeit_24_25/blob/development/Projektarbeit/Images/Map.png?raw=true)

### **Pause-Menü**

Das Pause-Menü wird mit P geöffnet und geschlossen. Beim Öffnen pausiert das Spiel und der Mauszeiger wird sichtbar. Aus dem Pause-Menü heraus kann gespeichert, ein vorhandener Spielstand geladen oder das Spiel beendet werden. Während aktiver Kämpfe ist das Pause-Menü gesperrt und wird automatisch geschlossen, bis der Kampf vorbei ist. Die Karte ist im Pause Menü oder im Game Over Menü nicht verfügbar. Beim Verlassen des Menüs wird der Mauszeiger wieder gesperrt und das Spiel fortgesetzt.

![image_alt](https://github.com/haithameleuch/Projektarbeit_24_25/blob/development/Projektarbeit/Images/PauseMenuScreen.png?raw=true)

### **Game Over Menü**

Die Game Over Ansicht erscheint, wenn die Gesundheit auf null fällt. Er zeigt die erreichte Ebene und bietet drei Optionen: Neues Spiel, Laden und Beenden. Neues Spiel startet eine frische Runde mit neuem Seed und Standardwerten. Laden stellt den letzten Spielstand her. Beenden schließt die Anwendung. In der Game Over Ansicht ist die Figur gesperrt. Die Zeit steht still. Der Mauszeiger ist sichtbar. Karte, Inventar und Pause-Menü sind deaktiviert.

![image_alt](https://github.com/haithameleuch/Projektarbeit_24_25/blob/development/Projektarbeit/Images/GameOverScreen.png?raw=true)

### **Minispiel Ansicht**

In der Nähe eines Zeichenbereichs für Ziffern oder Glyphen wechselst du mit G in die Zeichenansicht. Dabei wird eine separate Kameraansicht aktiviert, die sich ausschließlich auf die Zeichenfläche konzentriert und kurze Anleitungen einblendet. Du zeichnest mit gedrückter linker Maustaste, mit C leerst du die Fläche. Mit der rechten Maustaste lässt du die aktuelle Zeichnung auswerten. Das System zeigt die Vorhersage an und vergleicht sie mit der erwarteten Eingabe. Mit Tab kehrst du jederzeit in die First-Person-Ansicht zurück. Während der Zeichenansicht ist die Spielerbewegung deaktiviert, damit der Fokus vollständig auf dem Zeichnen liegt. Beim Betreten erscheinen die Hinweise automatisch, beim Verlassen des Interaktionsbereichs blenden sie sich wieder aus, wie in den beiden Abbildungen direkt darunter zu sehen ist.

![image_alt](https://github.com/haithameleuch/Projektarbeit_24_25/blob/development/Projektarbeit/Images/GlyphMiniGame.png?raw=true)
![image_alt](https://github.com/haithameleuch/Projektarbeit_24_25/blob/development/Projektarbeit/Images/DigitMiniGame.png?raw=true)

### **Kampf und Schießen**

Geschossen wird mit der Leertaste. Das Projektil folgt der aktuellen Blickrichtung des Spielers. Trifft ein Projektil auf ein Hindernis oder endet seine Flugzeit, verschwindet es automatisch. Die Projektile werden aus einem Objektpool entnommen und am Schusspunkt unmittelbar aktiviert. Dadurch bleiben die Schüsse flüssig und performant, auch bei schneller Abfolge.

![image_alt](https://github.com/haithameleuch/Projektarbeit_24_25/blob/development/Projektarbeit/Images/BattleScene.png?raw=true)

### **Spitzhacke**

An brüchigen Wänden erscheint eine Einblendung, wenn die Spitzhacke im rechten Hand Slot ausgerüstet ist. Der Schlag wird mit der rechten Maustaste ausgelöst. Mehrere Schläge reduzieren die Haltbarkeit der Wand, bis sie verschwindet und der Durchgang frei wird. Ein kurzer Hinweistext begleitet den Ablauf und blendet sich nach kurzer Zeit wieder aus.

![image_alt](https://github.com/haithameleuch/Projektarbeit_24_25/blob/development/Projektarbeit/Images/Pickaxe.png?raw=true)

## Interaktionen

Im Spiel interagiert man auf verschiedene Arten. Dazu gehören das Annähern an Objekte, das automatische Aufheben von Items, der Einsatz von Ausrüstung oder Verbrauchsgegenständen, das Lösen der Minispiele und Kämpfe. Hinweise erscheinen nur dort, wo sie wirklich benötigt werden. An den Zeichentafeln der Minispiele blendet sich in der Nähe eine kurze Anleitung ein, ebenso bei brüchigen Wänden. Items, Türen und auch der Level-Ausgang funktionieren ohne zusätzliche Bestätigung.

Items liegen sichtbar im Dungeon. Wenn der Spieler darüber läuft, werden sie automatisch eingesammelt und ins Inventar gelegt. Verbrauchsgegenstände wie Heiltränke wirken sofort und füllen direkt die Lebenspunkte auf. Ausrüstungsgegenstände verändern Attribute wie Leben, Schaden oder Geschwindigkeit, solange sie angelegt sind. Beim Zahlen-Minispiel, dem „Digit-Drawer“, beantwortest du zehn Fragen. Das Item erhältst du erst, wenn alle Antworten richtig waren. Beim Glyphen-Minispiel, dem „Glyph-Drawer“, müssen zuerst die passenden Glyphen-Items im Dungeon gefunden werden. Diese geben vor, welche Symbole gezeichnet werden sollen. Wird eine gefundene Glyphe korrekt nachgezeichnet, verschwindet sie aus dem Inventar. Die Anzahl der geforderten Glyphen ist zufällig und wird pro Ebene festgelegt. Erst wenn alle benötigten Glyphen gelöst sind, erhältst du den Boss Schlüssel.

Die Zeichenrätsel laufen über ein Canvas. In der Nähe der Tafeln wird erklärt, wie man in die Zeichenansicht wechselt, wie man zeichnet, die Fläche leert und wieder in die First Person Ansicht zurückgeht. Beim Digit-Drawer werden Fragen beantwortet, indem Ziffern gezeichnet werden. Beim Glyph-Drawer werden die im Dungeon gefundenen Symbole nachgezeichnet. Richtige Eingaben werden sofort geprüft. Eine Belohnung gibt es erst, wenn alle Aufgaben des jeweiligen Minispiels vollständig abgeschlossen sind.

Normale Türen öffnen und schließen sich automatisch. Solange kein Kampf läuft, sind sie offen. Betritt man jedoch einen Raum mit Gegnern, schließen sich die Türen und bleiben so lange zu, bis alle Gegner besiegt sind. Boss Türen lassen sich nicht direkt öffnen. Hierfür wird der Boss Schlüssel benötigt, den man in einem Nachbarraum des Boss-Raums einsetzt. Danach öffnen sich die Türen und bleiben für die aktuelle Ebene offen.

Brüchige Wände können mit einer Spitzhacke zerstört werden. Voraussetzung ist, dass die Spitzhacke im Ausrüstungs-Slot angelegt ist. Steht man in der Nähe einer solchen Wand, erscheint eine kurze Einblendung, wie sie eingesetzt wird. Die Wand besitzt Lebenspunkte, die als Zahl direkt angezeigt werden. Jeder Schlag senkt den Wert, bis er null erreicht. Dann verschwindet die Wand. Ihr aktueller Zustand und die verbleibenden Lebenspunkte werden im Spielstand gespeichert, solange man sich auf derselben Ebene befindet.

Im Kampf richten sich Projektile nach der Blickrichtung des Spielers. Ein Treffer zieht dem Gegner Lebenspunkte ab, die als Zahl über ihm sichtbar sind. Gegner verursachen Schaden, wenn sie den Spieler treffen oder berühren. Während eines Gefechts bleiben Menüs gesperrt und Türen geschlossen. Erst nach dem Sieg werden sie wieder freigegeben. Damit Schüsse flüssig bleiben, stammen die Projektile aus einem Objektpool und werden nach der Benutzung dorthin zurückgeführt.

Nach einem besiegten Boss erscheint ein Ausgang. Betritt man ihn, startet die nächste Ebene mit einem vollständig neu generierten Dungeon. Die neue Ebene verhält sich wie ein frischer Durchgang. Räume, Türen, Wände, Gegner und Items werden neu angeordnet. Boss Türen sind zu, als hätte man ein neues Spiel begonnen. Der Fortschritt der vorherigen Ebene beeinflusst das neue Layout nicht. Lädt man später einen gespeicherten Spielstand, landet man wieder an der zuletzt gesicherten Position der alten Ebene.

Der Gesundheitszustand wird durch eine rote Vignette am Bildschirmrand angezeigt. Sinkt die Gesundheit unter die Hälfte, färbt sich der Rand rot. Je weiter die Lebenspunkte sinken, desto stärker wird dieser Effekt. So erkennt der Spieler sofort, wenn Gefahr droht, ohne ständig auf Anzeigen achten zu müssen.

## Menü & UI

Das Interface ist bewusst schlank gehalten, damit der Fokus auf der Spielwelt bleibt. Permanente UI-Elemente sind auf das Nötigste reduziert und treten nur dann in den Vordergrund, wenn es für die Orientierung sinnvoll ist. Informationen erscheinen in drei Ebenen: dauerhaft sichtbare Hinweise, kurze Einblendungen direkt in der Welt und klar abgegrenzte Menüs.

Dauerhaft sichtbar sind der Lebensbalken oben links und die rote Vignette, die bei sinkender Gesundheit stärker wird. Zahlen über Gegnern und die restlichen Lebenspunkte brüchiger Wände werden direkt in der Spielwelt eingeblendet. So bekommt der Spieler präzises Feedback, ohne dass große Elemente der Benutzeroberfläche die Sicht verdecken.

Die Menüs sind klar getrennt und verhalten sich konsistent. Es ist immer genau eine überlagernde Ansicht aktiv. Öffnest du eine andere, schließt sich die zuvor geöffnete automatisch. Es gibt den Startbildschirm mit Start, Laden und Beenden. Die Karte legt sich als Einblendung über das laufende Spiel und ist im Pause-Menü und im Game Over Bildschirm ausgeblendet. Das Inventar pausiert das Spiel, zeigt Raster und Ausrüstungsplätze und macht den Mauszeiger frei. Die Minispiel-Ansicht wechselt auf die Zeichenfläche, blendet kurze Hinweise ein, der Spieler bleibt stehen. Das Pause-Menü hält das Spiel an, zeigt die aktuelle Ebene und bietet Speichern, Laden und Beenden. Während eines Kampfes ist es gesperrt und schließt sich automatisch. Die Game Over Ansicht erscheint bei null Gesundheit, zeigt die erreichte Ebene und bietet Neues Spiel, Laden und Beenden.

Start- und Pause-Menü übernehmen die Verwaltung des Spielfortschritts. Es gibt genau einen Speicherstand. Beim Speichern wird der aktuelle Zustand in eine JSON-Datei geschrieben, nachdem die benötigten Werte ermittelt wurden, zum Beispiel Spieler Position und Blickrichtung, Kameraausrichtung, Inventar, Ausrüstung, Statistiken, Tür- und Raumzustände sowie die aktuelle Ebene. Speichern in Gegner- oder Bossräumen ist bewusst deaktiviert, um unfaire Situationen zu vermeiden und die Speicherdatei schlank zu halten. Laden stellt einen vorhandenen Spielstand her und lädt die Szene mit den gespeicherten Werten neu. Ist kein gültiger Spielstand vorhanden, bleibt man im Startmenü. Start erzeugt einen neuen Seed, generiert die Szene und legt anschließend einen initialen Speicherstand an. Beenden schließt die Anwendung ohne zusätzliches Speichern. Nicht gesicherter Fortschritt geht verloren. 

Ziel ist einfache Lesbarkeit und eine verlässliche Bedienung. Kurze Texte, dezente Einblendungen und Feedback direkt in der Welt halten den Blick auf das Spiel, und das einheitliche Verhalten der Menüs macht jederzeit klar, ob das Spiel läuft, pausiert oder Eingaben gerade an die Benutzeroberfläche gehen.

## Bekannte Bugs / Hinweise

Beim Betreten von Gegner- oder Bossräumen können sich die Türen schließen, während der Spieler noch genau auf der Schwelle steht. In diesem Sonderfall lässt sich der Raum manchmal wieder nach außen verlassen, obwohl der Kampf bereits begonnen hat. Das passiert nur, wenn man sehr langsam durch die Tür geht und der Schließvorgang genau in dem Moment auslöst, in dem der Spieler noch teilweise im Türbereich steht. Problemumgehung: Räume zügig und vollständig betreten, bevor man stehen bleibt. Geplante Abhilfe: Beim Schließen prüfen, ob sich der Spieler noch im Kollisionsbereich der Tür befindet, und ihn kurz nach innen schieben, bevor die Tür schließt.

Außerdem lässt sich das Glyphen-Minispiel auch dann korrekt lösen, wenn die passenden Glyphen-Items vorher nicht eingesammelt wurden. Das verschafft keinen spielerischen Vorteil, kann aber dazu führen, dass später gefundene Glyphen-Items unnötig Inventarplatz belegen. Problemumgehung: Erst die zugehörigen Glyphen-Items einsammeln oder überflüssige Items im Inventar manuell verwerfen. Eine mögliche zukünftige Lösung wäre, vor der Wertung zu prüfen, ob das passende Item vorhanden ist.

Selten kann es vorkommen, dass prozedural erzeugte Türen schmaler sind als die effektive Breite des Spielers. Der Spieler nutzt zur Kollision einen Capsule-Cast anstelle eines starren Colliders. Die Kapselbreite wurde zwar angepasst, um Hängenbleiben an Kanten zu vermeiden, in sehr schmalen Türöffnungen passt man aber gelegentlich nicht hindurch. Problemumgehung: leicht seitlich versetzen und schräg ansetzen oder einen anderen Zugang wählen. Geplante Abhilfe: eine Mindestbreite für Türöffnungen bei der Generierung erzwingen oder die effektive Kapselbreite beim Durchqueren enger Passagen kurzzeitig verringern.

Vor Boss Räumen oder vor dem Level Ausgang lohnt sich ein manueller Speicherpunkt über das Pause-Menü. Nach dem Betreten des Ausgangs startet eine neue Ebene mit frischem Layout und neuen Gegnern, eine Rückkehr ist nicht vorgesehen. Für die Minispiele gilt: sauber und mittig zeichnen und im Zweifel mit C die Fläche leeren. Brüchige Wände reagieren nur, wenn die Spitzhacke im rechten Hand-Slot ausgerüstet ist. Erst dann erscheint die kurze Einblendung in der Nähe der Wand. Die Karte legt sich über das laufende Spiel und pausiert somit nicht, daher besser in sicheren Räumen nutzen. Während aktiver Kämpfe ist das Pausemenü gesperrt. Das Inventar pausiert das Spiel und sollte idealerweise nur genutzt werden, wenn der Raum bereits gesichert ist.