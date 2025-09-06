## Dungeon-Generierung

## Gegner-KI und Kampfmechaniken

Wir haben im Rahmen der Entwicklung insgesamt 8 Gegnertypen konzipiert, nämlich Nahkampf-, Fernkampf- und Kombinationsgegner. Diese wurden einerseits mithilfe der ML Agents-Bibliothek und verstärktem Lernen trainiert, wie wir in den folgenden Kapiteln erläutern werden, und andererseits haben wir bereits trainierte Modelle kombiniert, um neue Gegnertypen mit kombinierten Fähigkeiten zu entwickeln.

Die Enemy-Typen sind:

### Nahkampf-Gegner
- Bigstalker
- Ministalker
- Ghost

### Fernkampf-Gegner
- Shooter
- Drone

### Boss-Gegner
- Spawner 1 (kleine Gegner)
- Spawner 2 (Dronen)
- Finder

Im Folgenden werden wir jedem Typ näher erläutern:

---

### Nahkampf-Gegner

#### Bigstalker
Der „Bigstalker“ ist ein Nahkampfgegner, der den Spieler aktiv verfolgt. Seine Bewegungssteuerung erfolgt über ein neuronales Netzwerk mit kontinuierlichen Aktionsaufgaben, wodurch flüssige, physikbasierte Bewegungen und Drehungen ermöglicht werden. Zu den Eingabedaten des Netzwerks gehören der Richtungsvektor zum Spieler (3 Werte), die eigene Vorwärtsrichtung (3 Werte) und der Winkel zum Spieler (1 Wert). Das Netzwerk generiert zwei kontinuierliche Aktionswerte als Ausgaben, die die Vorwärts-/Rückwärtsbewegung und die Drehung nach links oder rechts steuern. Das Belohnungssystem ist so konstruiert, dass es positive Belohnungen für das Annähern an den Spieler, das Ausrichten auf den Spieler und das Erreichen des Spielers gibt. Negative Belohnungen gibt es für Kollisionen mit Wänden, das Steckenbleiben oder ineffizientes Verhalten. Typischerweise ist der Bigstalker ein einzelner, größerer und stärkerer Gegner.

#### Ministalker
Diese Art von Gegner verhält sich genauso wie Bigstalker, mit dem entscheidenden Unterschied, dass sie kleiner und schneller sind und in größerer Zahl vorkommen.

#### Ghost
Der „Ghost“ ist ein agiler Nahkampfgegner, der sich unvorhersehbar verhält. Seine Bewegungen werden durch ein neuronales Netzwerk gesteuert. Das Netzwerk verwendet den normalisierten Richtungsvektor zum Spieler, seine eigene Vorwärtsrichtung und den normalisierten Winkel zum Spieler als Eingabedaten, insgesamt sieben Werte. Der Ghost besitzt besondere Spezialfähigkeiten, die seine Interaktion mit dem Spieler beeinflussen. Dazu gehören die Fähigkeit, sich selbst unsichtbar zu machen, wobei die Durchsichtigkeit des Materials regelmäßig verändert wird, um die visuelle Wahrnehmung zu beeinträchtigen, sowie eine Dashbewegung, bei der eine schnelle seitliche Bewegung mittels linearer Interpolation (Lerp) ohne Teleportation erfolgt. Das Belohnungssystem des Netzwerks ist so konzipiert, dass es positive Belohnungen für die Reduzierung der Entfernung zum Spieler, die Annäherung an den Spieler und die Körperberührung des Spielers gibt. Negative Belohnungen gibt es bei Kollisionen mit anderen Hürden, beim Feststecken oder bei ineffizienter Zeitnutzung. 

---

### Fernkampf-Gegner

#### Shooter
Der „Shooter“ ist ein unbeweglicher und stationärer Gegner, dessen Bewegungsmöglichkeiten durch einen Rigid Body eingeschränkt sind und der den Spieler mit gezielten Projektilangriffen bekämpft. Zu seinen Steuerungsmöglichkeiten gehört die horizontale Drehung, um sich auf den Spieler zu orientieren. Das Netzwerk verwendet den Richtungsvektor zum Spieler, das Leben des Spielers und den Winkel zum Ziel als Eingaben. Die Aktionen umfassen sowohl kontinuierliche Drehbewegungen als auch eine diskrete Schlussaktion.  
Die Projektilmechanik nutzt Object-Pooling, um die Berechnungseffizienz zu erhöhen und eine Abkühlzeit von 0,5 Sekunden zwischen den Schüssen zu implementieren. Die Genauigkeit der Angriffe wird durch die exakte Ausrichtung des Schusspunkts bestimmt. Das Belohnungssystem ist so konzipiert, dass präzises Zielen und das Besiegen des Spielers positiv verstärkt werden, während ineffiziente Aktionen, wie z. B. Zeitverschwendung, negativ bewertet werden.

#### Drone
Eine weitere Variation des Shooters ist die „Drohne“, ein fliegender Gegner, der nach denselben Methoden wie der Shooter operiert, jedoch zusätzlich in der Lage ist, in großer Höhe zu agieren. Die Drohne kann ihre Position im dreidimensionalen Raum kontinuierlich anpassen und den Spieler mit gezielten Projektilangriffen angreifen. 

---

### Boss-Gegner

#### Spawnlings
Der Spawnling ist ein beweglicher Nahkampfgegner, der den Spieler aktiv verfolgt und außerdem die Fähigkeit besitzt, kleinere Gegner zu spawnen. In Bezug auf seine Bewegungsfähigkeiten ähnelt er Gegnern wie dem Big Stalker und dem Small Stalker. Eine der besonderen Fähigkeiten des Spawnling ist es, zusätzliche kleine Spawnlinge zu spawnen, um den Spieler zu überwältigen. Außerdem passt er seine Bewegungsgeschwindigkeit dynamisch an die Entfernung zum Spieler an. Sowohl die Spawn-Rate als auch die Art der erzeugten Gegner können mithilfe vordefinierter Prefabs konfiguriert werden. Die Bilder zeigen zwei Arten von Prefabs, die wir miteinander verbunden haben: Drones und Smallstalkers.

#### Finder
Der „Finder“ ist ein Verfolger-Gegner, der den optimalen Pfad zum Spieler berechnet, selbst in komplexen Umgebungen. Seine Steuerung umfasst dynamische Hindernisvermeidung sowie adaptive Pfadfindung, die es ihm ermöglicht, Wände und Türen effizient zu umgehen. Das Verhalten des Finders ist eingeschränkt, wenn der Spieler für ihn unzugänglich ist, wodurch realistische Einschränkungen in der Bewegung und Entscheidungsfindung simuliert werden.

---

### Übersichtstabelle der Gegnertypen und des Spielers

| Type            | Leben | Schaden | Geschwindigkeit | Spawn-Intervall |
|-----------------|-------|---------|----------------|----------------|
| Player          | 100   | 5       | 7              | -              |
| BigStalker      | 50    | 15      | 3              | -              |
| MiniStalker     | 20    | 8       | 7              | -              |
| Shooter         | 100   | -       | -              | -              |
| Drone           | 60    | -       | -              | -              |
| Ghost           | 30    | 5       | 6              | -              |
| Finder          | 50    | 3       | 10             | -              |
| Spawnling1      | 500   | 20      | 5              | 5              |
| MiniHunter      | 20    | 6       | 6              | -              |
| Spawnling2      | 500   | 20      | 5              | 4              |
| Drone (Hunter)  | 30    | -       | -              | -              |


## Reinforcement Learning and ML-Agent
**Reinforcement Learning (RL)** ist ein Teilgebiet des maschinellen Lernens, bei dem ein Agent durch Interaktion mit einer Umgebung lernt, optimale Handlungen auszuführen.

---

### Diagramm von Reinforcement Learning

Das gezeigte Diagramm stellt den grundlegenden Kreislauf des Reinforcement Learning (RL) anschaulich dar:

- **Links:** Das Gehirn-Symbol repräsentiert den „Agenten“. Dieser Agent trifft Entscheidungen auf Basis seiner Beobachtungen und Strategie (Policy).  
- **Rechts:** Das Rechteck steht für die „Umgebung“ (Environment), mit der der Agent interagiert.  

Der Prozess läuft in folgenden Schritten ab:

1. **Agent:** Das lernende „Subjekt“, das Aktionen ausführt.  
2. **Action (Aktion):** Der Agent führt eine Aktion aus, um die Umgebung zu beeinflussen.  
3. **Environment (Umgebung):** Die Umgebung verändert sich durch die Aktion und sendet daraufhin Informationen zurück.  
4. **Reward (Belohnung):** Der Agent erhält ein Belohnungssignal, das anzeigt, wie gut oder schlecht seine Aktion im aktuellen Kontext war.  
5. **State (Zustand):** Zusätzlich erfährt der Agent den neuen Zustand der Umgebung.  

**Ziel:** Die kumulative Belohnung über Zeit maximieren.

## MiniGames und Rätsel-Mechaniken
Das Projekt enthält zwei Minispiele, die den Spielern zusätzliche Chancen und Belohnungen bieten. Mit dem **Digit Drawer** können Spieler Zahlen auf eine Canvas zeichnen, die dann von der KI erkannt werden, um Fragen im Spiel zu beantworten. Der **Glyph Drawer** erweitert dieses Prinzip auf komplexere Symbole (Glyphen), die die Spieler im Dungeon entdecken und dann korrekt nachzeichnen müssen. Durch das Erfüllen dieser Minispiele erhalten die Spieler zwei besondere Items, die im Spiel verwendet werden können und so ihren Fortschritt erheblich beeinflussen.

---

### Prinzip des Zeichnens auf dem Canvas

Im MiniGame gibt es ein Canvas, auf dem der Spieler mit der Maus malen kann. Das Prinzip ist wie folgt:

#### Canvas-Initialisierung
- Zu Beginn wird eine 2D-Textur mit weißer Füllung erstellt, die die Pixel des Canvas repräsentiert.

#### Zeichnen
- Wenn der Spieler die linke Maustaste gedrückt hält, wird die Position der Maus auf die Canvas-Oberfläche transferiert.
- Von der Mausposition aus wird ein Strahl in die 3D-Spielwelt geschossen (**ScreenPointToRay**).
- **Physics.Raycast** berechnet den Treffpunkt auf der Canvas.
- Der Weltpunkt wird in lokale Canvas-Koordinaten umgewandelt.
- Die lokalen Koordinaten werden auf die Pixel der Textur übertragen.
- Die Pixel innerhalb des Radius der Pinselgröße werden schwarz gefärbt.
- Anschließend werden die aktuelle für glatte Linien und die letzte Pixelposition interpoliert.

#### Textur-Update
- Nach jeder Änderung wird die Textur aktualisiert und auf das Canvas-Material angewendet, sodass der Spieler die gezeichneten Linien in Echtzeit sieht.

#### Zurücksetzen
- Mit der Taste **C** kann das Canvas auf weiß zurückgesetzt werden, um neu zu zeichnen.

#### Vorverarbeitung für die KI
- Vor der Klassifizierung wird das gezeichnete Bild auf **28×28 Pixel** skaliert.
- Bei Ziffern werden die Farben invertiert, damit die KI die Ziffer richtig erkennt.

---

### Digit Drawer

- Hier werden mehrere Fragen gestellt. Jede Frage erfordert eine numerische Antwort (0–9).
- Der Spieler zeichnet die Zahl auf dem Bildschirm.
- Die KI erkennt die gezeichnete Zahl, und die Anzeigetafel zeigt die Entropie jeder Ziffer im Detail an.
- Wenn der Spieler alle Fragen richtig beantwortet, erhält er den sogenannten **"The One Ring"**, der den Spieler in Bezug auf Schaden und Geschwindigkeit stärker macht.

#### Implementierung im Detail

1. **Fragen-Management (QuestionManager):**  
   Alle Fragen und Antworten sind als Question-Objekte gespeichert. Beim Spielstart wird eine zufällige Frage angezeigt.

2. **Zeichnen auf dem Canvas (CanvasDraw):**  
   Der Spieler zeichnet die Antwort auf dem Canvas.

3. **KI-Klassifizierung (Classifier):**  
   - Die vom Spieler gezeichnete Zahl wird auf 28×28 Pixel skaliert und ggf. invertiert.
   - Ein neuronales Netzwerk (Unity Sentis / Tensor) verarbeitet das Bild.
   - Das Modell liefert Wahrscheinlichkeiten für alle Ziffern; die Ziffer mit der höchsten Wahrscheinlichkeit wird als Vorhersage verwendet.

4. **Überprüfung und Belohnung:**  
   - Vorhergesagte Ziffer wird mit der richtigen Antwort verglichen (CheckAnswer).  
   - Korrekte Antwort → Zähler erhöht, Fortschritt im UI angezeigt (z. B. „3/10 richtig“).  
   - Nach einer bestimmten Anzahl korrekter Antworten kann **"The One Ring"** im Spiel spawnen.  
   - Falsche Antwort → keine Belohnung, Frage kann erneut versucht werden.

5. **UI und Spielerfeedback:**  
   - Zeigt Erfolgsmeldungen wie „Done!“ oder „You have The One Ring!“  
   - Das Fragenboard zeigt „No Questions!“ wenn alle Fragen beantwortet sind.

---

### Glyph Drawer

- Jede Aufgabe verlangt das Zeichnen von Glyphen, die bestimmten Symbolen oder Elementen in einer Liste zugeordnet sind.  
- Glyphen werden auf einem Board dargestellt.

#### Glyphenliste

| Glyph name |
|------------|
| Air        |
| Fire       |
| Water      |
| Earth      |
| Energy     |
| Time       |
| Power      |
| Light      |

- Um zu wissen, wie eine Glyphe aussieht, muss der Spieler die entsprechenden Items im Dungeon finden.  
- Nach dem Finden der Items kann der Spieler die Glyphen korrekt zeichnen; diese werden im Inventory verfügbar.  
- Der Spieler zeichnet die Glyphen auf dem Canvas.  
- Die KI erkennt die gezeichnete Glyphe.  
- Korrekte Zeichnung → Belohnung (z. B. Entfernen der Glyphe aus der Aufgabenliste, Fortschritt im Spiel, Spawn eines Objekts).

#### Implementierung im Detail

1. **Glyph-Management (CanvasDraw / RefGlyph):**  
   - Alle erwarteten Glyphen werden als Liste von Indizes gespeichert.  
   - Jede Glyphe ist in einem Dictionary mit einem Namen verknüpft (z. B. 0 → „air“).  
   - Das Spiel zeigt dem Spieler den Namen der Glyphe an, die er zeichnen soll.  
   - Nach erfolgreichem Zeichnen wird die Glyphe aus der Liste entfernt.

2. **KI-Klassifizierung (Classifier):**  
   - Gezeichnete Glyphe wird auf 28×28 Pixel skaliert, in Graustufen konvertiert und normalisiert.  
   - Ein neuronales Netzwerk (Unity Sentis / Tensor) verarbeitet das Bild und gibt Wahrscheinlichkeiten für alle Glyphen aus.  
   - Die Glyphe mit der höchsten Wahrscheinlichkeit wird als Vorhersage verwendet.

3. **Dataset für Glyphen-Minispiel:**  
   - 8 Klassen: „air“, „earth“, „energy“, „fire“, „light“, „power“, „time“, „water“  
   - Pro Klasse: 250–500 Beispiele  
   - Aufteilung: 80 % Training, 10 % Test, 10 % Evaluation  
   - CNN: mehrere Faltungs- und Pooling-Schichten, gefolgt von voll verbundenen Schichten  
   - Loss-Funktion: Cross-Entropy Loss  
   - Optimizer: Adam mit Lernrate 0,001  
   - Analyse: Confusion Matrices zeigen, dass die meisten Klassen korrekt vorhergesagt werden  
   - Trainingsgenauigkeit: stabilisiert sich nach einigen Epochen bei fast 100 %  
   - Modell wurde als ONNX-Datei exportiert und in Unity eingebunden

#### UI und Spielerfeedback

- Die aktuelle Glyphe wird im UI angezeigt (z. B. „fire“).  
- Während des Zeichnens verarbeitet die KI das Bild in Echtzeit und zeigt Wahrscheinlichkeiten für Vorhersagen an.  
- Fortschritt der Spieleraufgaben wird angezeigt, sodass er sehen kann, welche Glyphen korrekt gezeichnet wurden.  
- Nach dem Zeichnen aller Glyphen wird ein spezielles Objekt, der **Boss-Ram-Schlüssel**, in der Nähe des Canvas gespawnt.  
- UI-Meldung: „You have the boss key!“  
- Wenn keine Glyphen mehr zur Verfügung stehen → „No Glyphs!“


## Items & Inventarsystem

## UI & Navigation

## Alternativen und Entscheidungen
