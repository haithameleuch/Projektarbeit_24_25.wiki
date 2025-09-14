## Spielstart

## Steuerung

## Interaktionen

## Menü & UI
### Start/Pause-Menü:
Da Start und Pause Menü ähnliche Funktionen haben, werden diese zusammen behandelt. Die beiden Menüs dienen zur Steuerung des Speicherns, Ladens und neuen Versuchens.
Dabei ist wichtig zu erwähnen, dass immer nur ein einziger Spielstand gespeichert werden kann. Sollte mehrfach gespeichert werden bleibt nur der letzte erhalten.
#### Pause-Menü:
Während das Spiel läuft, ist es zu jeder Zeit möglich, mit der Taste [P] das Pause-Menü aufzurufen. Sobald das Pause-Menü geöffnet ist, wird die gesamte Spielwelt eingefroren, sodass Gegner sich nicht mehr bewegen und angreifen, aber auch der Spieler nicht mehr in die Welt eingreifen kann. Stattdessen kann der Spieler drei Knöpfe bedienen oder wieder mit [P] ins Spiel zurückkommen. Die drei Knöpfe sind:
Save
Load
Exit
#### Start-Menü:
Wenn das Spiel gestartet wird, erscheint als erstes der Startbildschirm. Darauf sind drei Knöpfe unterhalb des Titels zu sehen. Diese drei Knöpfe sind:
Start
Load
Exit
Die Funktion der Load- und Exit-Knöpfe unterscheidet sich kaum zwischen Start- oder Pause-Menü.
#### Save:
Bei der Betätigung des Save-Knopfes wird der momentane Spielstand in eine JSON-Datei geschrieben. Der momentane Spielstand wird dann erst aktualisiert, indem die benötigten Werte (Spielerposition, Inventar, etc.) abgefragt werden.
Wir haben uns dazu entschieden, dass es nicht möglich ist, innerhalb eines Gegner/Boss Raums zu speichern. Das hat mehrere Gründe, zum Einen umgehen wir das Problem, dass Gegner eventuell vor dem Spieler aktiv werden könnten oder der Spieler nach längerer Zeit zurückkommt und direkt überfordert ist. Zum Anderen müssen wir so keine Daten von Gegnern abspeichern, die die Save-File sehr stark anwachsen lassen würden. So reicht der Seed des Zufallsgenerators aus, damit die Gegner richtig erscheinen. Außerdem wird gespeichert, falls der Raum bereits besucht wurde und damit die Gegner besiegt wurden, um keine neuen Gegner zu erzeugen.
#### Load:
Der Load Knopf ist das Gegenteil zum Save Knopf. Der Load Knopf liest die abgespeicherte Datei und lädt die darin enthaltenen Daten. Nach dem Laden der Daten wird die Szene neu geladen, erhält aber die neuen Werte. Das Laden ist auch in Gegner/Boss Räumen möglich. Sollte der Load Knopf betätigt werden, ohne dass eine Datei selbst erstellt wurde, gibt es zwei Möglichkeiten. Im Startbildschirm wird eine neue Datei erstellt und der Vorgang läuft, als wäre auf Start gedrückt worden. Im Pause-Menü hingegen wird der Start des Levels geladen, weil dieser automatisch gespeichert wird, beim Erstellen des ersten Levels.
#### Start:
Der Startknopf generiert einen neuen Seed für den Zufallsgenerator und lässt die Szene erstellen. Nachdem die Szene erstellt wurde, werden die Daten einmal gespeichert.
#### Exit:
Der Exit-Knopf ist dafür da, um das Spiel zu beenden. Es wird nichts gespeichert, das heißt, aller Fortschritt ginge verloren, wenn nicht vorher der Save-Knopf gedrückt wird.

### MiniGames:
Die Zeichen-Steuerung ermöglicht dem Spieler, mit dem Zeichenbereich zu interagieren. Beim Betreten des Interaktionsbereichs werden erste Hilfestellungen angezeigt, um auf die Malmöglichkeiten zu verweisen. Durch Drücken der **Taste [G]** wechselt das System in den Draw-Modus: Die Kamera fokussiert den Zeichenbereich automatisch und es erscheinen detaillierte Anweisungen. Dazu gehören das Zeichnen mit der **linken Maustaste**, das Löschen mit der **Taste [C]** und das Vorhersagen der eingegebenen Zahl mit der **rechten Maustaste**. Dies führt den Spieler Schritt für Schritt durch die Bedienung.
Im Draw-Modus ist die normale Spielerbewegung deaktiviert, da hier eine separate Kameraansicht verwendet wird, die sich ausschließlich auf den Zeichenbereich konzentriert. Dadurch wird sichergestellt, dass der Fokus vollständig auf dem Zeichnen liegt und keine Ablenkungen durch Bewegungen auftreten. Der Spieler kann jederzeit durch Drücken der **Taste [Tab]** zum normalen Modus zurückkehren. In diesem Modus stehen wieder die üblichen Bewegungsfunktionen zur Verfügung, während die speziellen Zeichenfunktionen und die feste Kameraausrichtung deaktiviert sind. Wenn der Spieler den Interaktionsbereich verlässt, verschwinden alle angezeigten Hinweise automatisch, wodurch ein klarer Übergang zwischen den Modi gewährleistet ist.


## Bekannte Bugs / Hinweise
### Übrig behalten von Glyphen:
Bei unserem Glyphen-Minispiel ist es möglich, wenn die Zeichen auswendig gelernt wurden, zu zeichnen, ohne die Items vorher eingesammelt zu haben. Das birgt für den Spieler keinen Vorteil und als einziger Nachteil, dass das Inventar irgendwann überfüllt sein könnte. Das ist aber auch kein Problem, da Items manuell aus dem Inventar geworfen werden können.
