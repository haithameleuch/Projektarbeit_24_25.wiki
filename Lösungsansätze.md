## Dungeon-Generierung
Da wir einen Dungeon mit unterschiedlich geformten Räumen haben wollten, haben wir uns dafür entschieden, den Dungeon zufällig zu generieren. Das Problem daran war, dass es sehr komplex gewesen wäre, den Dungeon zufällig mit verschieden großen und geformten Räumen zu erstellen, weil die Räume ineinander hätten generiert werden können. Um dieses Problem zu lösen, entschieden wir uns, den Dungeon als Voronoi-Diagramm zufälliger Punkte innerhalb eines Quadrats zu generieren. Die Größe des Quadrats gibt die Dungeon-Größe an und ist wie die Anzahl der Voronoi-Sites konfigurierbar.
Die Implementierung des Voronoi-Diagramms findet mit Hilfe der Delaunay-Triangulierung statt, da zwischen dem Voronoi-Diagramm und der Triangulierung eine Dualität besteht. Die Delaunay-Triangulierung ist über den Bowyer-Watson-Algorithmus implementiert.

### Geometrie:
Um die Implementation der Algorithmen zu vereinfachen, sind vier Helfer Klassen geschrieben worden. Diese sind:
Point
Edge
Triangle
Circle

#### Point:
Die Point Klasse enthält die Koordinaten des Punktes als zwei Floats, eine Methode zum Vergleich zweier Punkte und eine Methode, um die Distanz zwischen zwei Punkten zu berechnen.

#### Edge:
Die Edge-Klasse wird benutzt, um eine Kante anhand von zwei Punkten darzustellen. Neben dem Start- und Endpunkt bekommt jede Edge eine eigene ID, die später bei der Erstellung des Graphen und der Platzierung der Türen verwendet wird. Außerdem gibt es auch hier eine Vergleichsmethode, aber auch eine Methode, die prüft, ob zwei Edges sich schneiden.
Triangle:
Das Dreieck wird als Liste von drei Punkten erzeugt, enthält aber auch eine Liste der drei Kanten. Außerdem kann bei einem Dreieck geprüft werden, ob ein Punkt oder eine Kante in dem Dreieck ist, sowie ob sich ein Punkt im Umkreis des Dreiecks befindet.

#### Circle:
Diese Klasse speichert einen Kreis durch einen Mittelpunkt und einen Radius und ist eine reine Datenklasse.

### Bowyer-Watson:
Der Bowyer-Watson-Algorithmus generiert die Delaunay-Triangulierung, indem zunächst ein Super Dreieck generiert wird. Dieses Super Dreieck ist groß genug, dass alle anderen Punkte innerhalb dieses Dreiecks liegen. Danach passieren für jeden Punkt nacheinander die folgenden drei Schritte:
Füge den Punkt hinzu
Prüfe welche Dreiecke der Triangulierung verletzt wurden (ein Dreieck gilt als verletzt, wenn ein Punkt der nicht zum Dreieck gehört innerhalb des Umkreises liegt)
Entferne die verletzten Dreiecke und füge neue hinzu, die eine gültige Triangulierung liefern
Sind alle Punkte hinzugefügt worden, werden alle Dreiecke, die einen Punkt des Super Dreiecks beinhalten, entfernt. Dadurch erhalten wir am Ende eine Liste von Dreiecken, die eine Delaunay-Triangulierung ergeben.


### Voronoi-Diagramm:
Um aus der Liste von Dreiecken ein Voronoi-Diagramm zu erstellen, müssen die Umkreismittelpunkte der benachbarten Dreiecke verbunden werden. Falls ein Dreieck keine drei Nachbarn hat (also am Rand der Triangulierung liegt), werden die Mittelsenkrechten jeder Seite ohne Nachbarn gebildet und gehen bis in die Unendlichkeit. Da unser Dungeon aber innerhalb einer Begrenzung liegt, müssen diese Kanten nur bis an die Dungeon Grenze verlängert werden und nicht bis in die Unendlichkeit. Allerdings war es nicht sehr einfach herauszufinden, welche Dreiecke Nachbarn sind, weshalb wir den Algorithmus angepasst haben (mehr zu den Problemen im Kapitel Probleme & Lösungen).
Wir haben den Algorithmus wie folgt angepasst:
Bilde die Mittelsenkrechten für jede Seite in jedem Dreieck
Gehe durch alle Mittelsenkrechten und prüfe, ob sie einen gemeinsamen Punkt haben (da die Edges alle so definiert wurden, dass der Umkriesmittelpunkt der Startpunkt und der Mittelpunkt der Dreieckskante der Endpunkt sind, ist das relativ simpel)
Verbinde die beiden Mittelsenkrechten zu einer längeren Kante
Verlängere alle Mittelsenkrechten, die nicht mit einer anderen verbunden wurden, bis zum Rand des Dungeons
Am Ende haben wir eine Liste von Edges, aus denen wir den Dungeon zusammenbauen.

### Dungeon in die Welt setzen:
Die Liste der edges ist bisher nur ein Code-Objekt und noch nichts in der Spielwelt sichtbares. Um den Dungeon nun bespielbar zu machen, haben wir eine Methode geschrieben, die entlang einer Edge Mauern platziert. Diese Methode berechnet als erstes die Länge der Kante, daraus wird berechnet, wie das Mauer Bauteil (“Prefab”) skaliert werden muss und wie viele Mauern benötigt werden. Denn wir setzen nicht eine lange Mauer, sondern mehrere Segmente, um die Platzierung der Türen und zerstörbaren Wände zu vereinfachen. Diese Methode rufen wir für jede Edge in unserem Voronoi-Diagramm auf. Zusätzlich wird an jedem Start- und Endpunkt eine Säule generiert, damit der Schnittpunkt der verschiedenen Mauern überdeckt wird.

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

### Stats:
Zuerst hatten wir ein Health-System, welches sich nur mit der Gesundheit beschäftigt hat und kein zentrales Interface bot. Da ein zentrales Interface für die Gesundheit von Spieler und Gegnern aber von Vorteil ist, haben wir uns entschieden, ein neues System zu entwickeln. In der Entwicklung des neuen Systems kam die Überlegung auch, eine zentrale Stelle für den Schaden und die Geschwindigkeit zu machen. Deshalb wurde das Stat-System entwickelt.
Das Stat-System ist eine Klasse, die zwei Listen von Floats verwaltet. Die eine Liste ist für die maximalen Stats, die andere ist für die momentanen Stats. Zur Verwaltung dieser Listen sind Getter- und Setter-Methoden implementiert und eine Methode, die beim Ausrüsten von Items aufgerufen wird.
Dabei war wichtig darauf zu achten, dass eine Erhöhung der momentanen Stats nicht den Wert des Maximums überschreitet, um Fehlverhalten vorzubeugen. Außerdem wurde darauf geachtet, dass Stats nicht negativ werden können, weil dadurch Probleme entstehen könnten (Beispielsweise würden die Gegner stärker, je mehr sie abgeschossen werden).
Die Methode für das Ausrüsten von Items behält im Gegensatz zu den einfachen Setter-Methoden den prozentualen Wert des Stats bei. Dafür haben wir uns entschieden, dass es nicht möglich ist, sich dadurch zu heilen, dass man eine Rüstung immer wieder an- und auszieht. Aber auch, damit nicht durch das Abrüsten der Tod des Spielers verursacht werden kann.


## Items & Inventarsystem
### Items:
Die Items sind Gegenstände, die im Dungeon verteilt werden und dem Spieler bestimmte Vorteile verschaffen können oder essentiell für den Fortschritt sind.
#### Allgemeines:
Alle Item-Typen haben ihre eigene Unterklasse der abstrakten Item-Klasse. Die Item-Klasse ist eine Scriptable-Object-Klasse, das bedeutet, dass Objekte dieser Klasse von überall in dem Spiel erreichbar sind und deshalb als Datenklassen sehr gut geeignet sind. Alle Items haben gemeinsam, dass sie einen Namen, eine Seltenheit, ein Spielobjekt, ein Icon haben und eine „Use“-Methode implementieren müssen.
Der Name spiegelt wider, wie das Item angezeigt wird, aber er wird auch für den Vergleich von Items verwendet. Er besitzt damit die Funktion einer ID.
Die Seltenheit sorgt dafür, wie wahrscheinlich ein Item im Dungeon erscheint und wird durch eine Farbe gezeigt:
Grün := Gewöhnlich
Blau := Ungewöhnlich
Lila := Selten
Gelb := Sehr selten
Das Spielobjekt ist eine Referenz auf ein „Prefab“, welches in der Spielwelt erzeugt und aufgesammelt werden kann.
Das Icon ist in der Ansicht des Inventars zu sehen und macht es dem Spieler leichter, die Gegenstände sofort zu erkennen.
Die „Use“-Methode muss von jeder Unterklasse selbst mit Funktionen versehen werden.

#### Equipment:
Die erste Unterklasse ist das Equipment. Das Equipment erhält, neben den von der Item-Klasse geerbten Werten, noch eine Liste von Floats, die die Erhöhung der Stats angibt und einen Integer-Wert zwischen 0 und 5, dieser gibt an, wo die Ausrüstung angelegt wird. Die „Use“-Methode dieser Klasse ist für das Ausrüsten und Ablegen der Gegenstände verantwortlich und die damit einhergehende Erhöhung oder Reduzierung der Stats.
Beim Equipment ist die Spitzhacke als besonderes Item noch hervorzuheben, weil sie es ermöglicht, bestimmte Wände innerhalb des Dungeons zu zerstören, um so neue Wege und Räume zu erreichen. Teilweise ist es so, dass die Spitzhacke essentiell zum Fortschritt ist, weil der Raum mit dem Boss-Schlüssel ohne Tür generiert werden kann.

#### Boss-Schlüssel:
Die zweite Unterklasse ist der Boss-Schlüssel. Dieser erhält keine neuen Werte, aber er implementiert in seiner „Use“-Methode die Logik, um den Boss-Raum zu öffnen und dabei verbraucht zu werden.
Consumables:
Die dritte Unterklasse sind die Consumables. Sie repräsentieren alle Items, die der Spieler benutzt, um einen oder mehrere Stats aufzufüllen. Dazu erhalten die Consumables einen Integer, der bestimmt, welcher Stat erhöht wird, und einen Float, der über die Menge entscheidet, die dem Stat hinzugefügt wird. Ähnlich wie beim Boss-Schlüssel wird durch die „Use“-Methode hier das Item verbraucht, aber anstatt eines Raumes zu öffnen, ist hier die Logik zum Erhöhen der Stats zu finden.

#### Glyphs:
Die vierte und letzte Unterklasse ist die Glyphs-Klasse. Diese Klasse implementiert keine Funktion für die „Use“-Methode und erhält keine neuen Werte. Sie dient lediglich als Daten-Klasse für die Glyphen des Minispiels. So ist es möglich, dass der Spieler die Glyphen in der Spielwelt finden und beim Minispiel zeichnen und damit verlieren kann.

### Inventar:
Das Inventar lässt sich mit der Taste “I” öffnen, dabei wird die Zeit im Spiel angehalten, sodass keine Interaktion in der Spielwelt möglich ist, sondern nur im Inventar. Bei geöffneten Inventar zeigt sich folgendes Bild:

---
#Bild einfügen
---

In dieser Ansicht ist es möglich, durch Linksklick einen der Slots (in diesem Bild hellgrau hinterlegt) zu markieren und dann mit “E” ein Item zu benutzen oder mit “O” ein Item aus dem Inventar zu entfernen, falls ein Item vorhanden ist. Das Verwenden der Items wird so durchgeführt, dass das Inventar die “Use”-Methode des ausgewählten Items aufruft. Das Entfernen der Items löscht ein Item aus dem Item Slot, sollte der Slot danach leer sein, wird er zurück auf “NULL” gesetzt.

## UI & Navigation

## Alternativen und Entscheidungen
