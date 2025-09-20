## Dungeon-Generierung
Da wir einen Dungeon mit unterschiedlich geformten Räumen haben wollten, haben wir uns dafür entschieden, den Dungeon zufällig zu generieren. Das Problem daran war, dass es sehr komplex gewesen wäre, den Dungeon zufällig mit verschieden großen und geformten Räumen zu erstellen, weil die Räume ineinander hätten generiert werden können. Um dieses Problem zu lösen, entschieden wir uns, den Dungeon als Voronoi-Diagramm zufälliger Punkte innerhalb eines Quadrats zu generieren. Die Größe des Quadrats gibt die Dungeon-Größe an und ist wie die Anzahl der Voronoi-Sites konfigurierbar.
Die Implementierung des Voronoi-Diagramms findet mit Hilfe der Delaunay-Triangulierung statt, da zwischen dem Voronoi-Diagramm und der Triangulierung eine Dualität besteht. Die Delaunay-Triangulierung ist über den Bowyer-Watson-Algorithmus implementiert.

### Geometrie
Um die Implementation der Algorithmen zu vereinfachen, sind vier Helfer Klassen geschrieben worden. Diese sind:
Point
Edge
Triangle
Circle

#### Point
Die Point Klasse enthält die Koordinaten des Punktes als zwei Floats, eine Methode zum Vergleich zweier Punkte und eine Methode, um die Distanz zwischen zwei Punkten zu berechnen.

#### Edge
Die Edge-Klasse wird benutzt, um eine Kante anhand von zwei Punkten darzustellen. Neben dem Start- und Endpunkt bekommt jede Edge eine eigene ID, die später bei der Erstellung des Graphen und der Platzierung der Türen verwendet wird. Außerdem gibt es auch hier eine Vergleichsmethode, aber auch eine Methode, die prüft, ob zwei Edges sich schneiden.
Triangle
Das Dreieck wird als Liste von drei Punkten erzeugt, enthält aber auch eine Liste der drei Kanten. Außerdem kann bei einem Dreieck geprüft werden, ob ein Punkt oder eine Kante in dem Dreieck ist, sowie ob sich ein Punkt im Umkreis des Dreiecks befindet.

#### Circle
Diese Klasse speichert einen Kreis durch einen Mittelpunkt und einen Radius und ist eine reine Datenklasse.

### Bowyer-Watson
Der Bowyer-Watson-Algorithmus generiert die Delaunay-Triangulierung, indem zunächst ein Super Dreieck generiert wird. Dieses Super Dreieck ist groß genug, dass alle anderen Punkte innerhalb dieses Dreiecks liegen. Danach passieren für jeden Punkt nacheinander die folgenden drei Schritte:
Füge den Punkt hinzu
Prüfe welche Dreiecke der Triangulierung verletzt wurden (ein Dreieck gilt als verletzt, wenn ein Punkt der nicht zum Dreieck gehört innerhalb des Umkreises liegt)
Entferne die verletzten Dreiecke und füge neue hinzu, die eine gültige Triangulierung liefern
Sind alle Punkte hinzugefügt worden, werden alle Dreiecke, die einen Punkt des Super Dreiecks beinhalten, entfernt. Dadurch erhalten wir am Ende eine Liste von Dreiecken, die eine Delaunay-Triangulierung ergeben.


### Voronoi-Diagramm
Um aus der Liste von Dreiecken ein Voronoi-Diagramm zu erstellen, müssen die Umkreismittelpunkte der benachbarten Dreiecke verbunden werden. Falls ein Dreieck keine drei Nachbarn hat (also am Rand der Triangulierung liegt), werden die Mittelsenkrechten jeder Seite ohne Nachbarn gebildet und gehen bis in die Unendlichkeit. Da unser Dungeon aber innerhalb einer Begrenzung liegt, müssen diese Kanten nur bis an die Dungeon Grenze verlängert werden und nicht bis in die Unendlichkeit. Allerdings war es nicht sehr einfach herauszufinden, welche Dreiecke Nachbarn sind, weshalb wir den Algorithmus angepasst haben (mehr zu den Problemen im Kapitel Probleme & Lösungen).
Wir haben den Algorithmus wie folgt angepasst:
Bilde die Mittelsenkrechten für jede Seite in jedem Dreieck
Gehe durch alle Mittelsenkrechten und prüfe, ob sie einen gemeinsamen Punkt haben (da die Edges alle so definiert wurden, dass der Umkriesmittelpunkt der Startpunkt und der Mittelpunkt der Dreieckskante der Endpunkt sind, ist das relativ simpel)
Verbinde die beiden Mittelsenkrechten zu einer längeren Kante
Verlängere alle Mittelsenkrechten, die nicht mit einer anderen verbunden wurden, bis zum Rand des Dungeons
Am Ende haben wir eine Liste von Edges, aus denen wir den Dungeon zusammenbauen.

### Dungeon in die Welt setzen
Die Liste der edges ist bisher nur ein Code-Objekt und noch nichts in der Spielwelt sichtbares. Um den Dungeon nun bespielbar zu machen, haben wir eine Methode geschrieben, die entlang einer Edge Mauern platziert. Diese Methode berechnet als erstes die Länge der Kante, daraus wird berechnet, wie das Mauer Bauteil (“Prefab”) skaliert werden muss und wie viele Mauern benötigt werden. Denn wir setzen nicht eine lange Mauer, sondern mehrere Segmente, um die Platzierung der Türen und zerstörbaren Wände zu vereinfachen. Diese Methode rufen wir für jede Edge in unserem Voronoi-Diagramm auf. Zusätzlich wird an jedem Start- und Endpunkt eine Säule generiert, damit der Schnittpunkt der verschiedenen Mauern überdeckt wird.

### Dungeon-Graph
Die Voronoi-Schritte liefern die Geometrie der Räume, also Mittelpunkte und Kanten. Damit daraus ein spielbares Level mit Regeln und Zuständen wird, legen wir einen Dungeon-Graphen an. Jeder Raum wird als Knoten mit stabiler ID und Mittelpunkt gespeichert. Zwei Knoten gelten als Nachbarn, wenn ihre Zellen im Voronoi-Diagramm eine gemeinsame Kante besitzen. Diese Kante erhält eine eindeutige Kanten-ID. Über diese IDs finden wir später die zugehörigen Tür- oder Wandobjekte in der Szene wieder und können sie gezielt ansteuern.

Zu jedem Raum halten wir zusätzliche Daten fest. Der Typ beschreibt die Rolle im Spielablauf. Der Besuchsstatus erlaubt es, Fortschritt auf der Karte zu markieren und Wiederholungen zu vermeiden. Der Innenradius ist der Radius des größten einpassenden Kreises im Raum. Er dient als sicherer Platzierungsbereich für Gegner, Items, Minispiele und Hindernisse. Für schnelle Zugriffe führen wir Lookup-Tabellen von ID zu Raum, von Mittelpunkt zu Raum und von Kanten-ID zu Tür-Objekt. Die Nachbarschaften leiten wir aus der Delaunay-Triangulierung ab, da dort stabile Nachbarbeziehungen entstehen.

Vor dem Einsatz im Spiel filtern wir sehr kurze Voronoi-Kanten heraus. Auf solchen Minikanten könnten Türen nur als enge Spalten entstehen, was zu Blockaden, Clipping oder unklaren Situationen führen würde. Durch das Filtern bleiben die Durchgänge breit genug, die Ausrichtung sauber und die Lesbarkeit hoch. Für Wegberechnungen verwenden wir eine Breitensuche. Auf Wunsch schließen wir den Bossraum aus, damit Pfade zu frühen Zielen nicht durch den Bossbereich führen. Diese Wahl verhindert Sackgassen und hält den Spielfluss klar.

### Raumtypen und Spielfortschritt
Nach dem Aufbau des Graphen weisen wir den Räumen Rollen zu. Der Startraum wird zufällig aus allen Räumen gewählt und dient als Spawnpunkt. Der Bossraum ist der Raum, der vom Start am weitesten entfernt liegt. Diese Wahl sorgt dafür, dass der Boss nicht direkt neben dem Start liegt und der Spieler erst einige Entscheidungen trifft, bevor er der Arena begegnet. Ein konfigurierter Anteil der übrigen Räume wird zu Itemräumen, Gegneräumen und Minigameräumen. Der Rest bleibt normale Räume, die nur als Verbindungen dienen.

Damit Fortschritt zuverlässig möglich bleibt, bestimmen wir einen kürzesten Pfad vom Start zu einem Itemraum. Wenn möglich, vermeiden wir dabei den Bossraum. Die Kanten dieses Pfads markieren wir als Pflichtkandidaten für Türen. Damit stellen wir sicher, dass der Spieler mindestens eine klare Route zu einer frühen Belohnung wie der Spitzhacke hat. So ist garantiert, dass der Spieler die nötige Ausrüstung erhält und das Level nicht in sich geschlossen bleibt.

### Türen
Wände entstehen segmentiert entlang der Voronoi-Kanten. Nur das mittlere Segment einer ausreichend langen Kante ist als Tür geeignet. Diese Regel verhindert, dass Türen zu nah an Ecken sitzen oder schräg geschnitten werden. Ob an einem Kandidaten eine Tür erscheint, bestimmen drei Bedingungen. Liegt die Kante an der Grenze zum Bossraum, wird dort eine Bosstür platziert. Liegt die Kante auf dem garantierten Pfad vom Start zu einem Itemraum, entsteht dort sicher eine Tür. Auf allen anderen Kandidaten entscheidet eine Grundwahrscheinlichkeit. So bleibt die Struktur nachvollziehbar und gleichzeitig abwechslungsreich.

Bosstüren erhalten eine besondere Behandlung. Wir richten das Eingangsobjekt zum Bossraum aus und korrigieren die Orientierung, falls nötig. Eine Nebelwand wird aktiviert und das sichtbare Türpanel schmaler eingestellt, damit die Passage erkennbar, aber gesperrt ist. Jede Tür registrieren wir unter ihrer Kanten-ID im Graphen. Ein Skript hört auf Ereignisse des Event-Managers und schaltet beim Öffnen den Collider ab und blendet das Tür-Objekt aus. Beim Schließen passiert das Gegenteil. Für Bosstüren gibt es eigene Ereignisse, damit sie unabhängig von normalen Türen geöffnet und geschlossen werden können. Diese Entkopplung verhindert, dass ein Raumkampf versehentlich eine Bosstür beeinflusst.

### Zerstörbare Wände
Wenn an einem Kandidaten keine Tür entsteht und keine Bosstür nötig ist, setzen wir dort häufig eine zerstörbare Wand. Diese Elemente sind Abkürzungen oder Geheimwege. Jede Wand besitzt wenige Lebenspunkte und lässt sich nur mit der Spitzhacke abbauen. Beim Treffer zeigen Textanzeigen kurz die aktuelle Lebenspunkte in einer passenden Farbe. Jede Wand erhält einen festen Index, über den Aktivzustand und Lebenspunkte gespeichert werden. Bei null Lebenspunkten wird das Objekt deaktiviert und bleibt auch nach einem Laden zerstört. Die Interaktion prüft, ob die Spitzhacke in der rechten Hand ausgerüstet ist, blendet bei Bedarf kurze Hinweise ein und sperrt während des Schwungs Bewegung und Schießen, damit die Rückmeldung eindeutig bleibt.

### Platzierung
Für alle Platzierungen nutzen wir den Innenradius des Raums als Sicherheitszone. Dadurch stehen Objekte nicht an Kanten, schneiden nicht in Türen und bleiben gut erreichbar. Die Verteilung erfolgt kreisförmig um den Mittelpunkt. Wir verwenden einen festen Abstand vom Zentrum, der sich an einem Anteil des Innenradius orientiert und zusätzlich gedeckelt ist. So entstehen gleichmäßige Muster, die in kleinen wie in großen Räumen funktionieren.

In Itemräumen erscheinen zwischen einer und vier Belohnungen. Ein Verteiler wählt die Gegenstände nach hinterlegter Seltenheit. Muss-Gegenstände wie Glyphen oder die Spitzhacke werden vorgezogen. Reicht die geplante Zahl an Slots nicht aus, erhöhen wir die Zuweisung über die Räume, bis alle Pflichtgegenstände im Level liegen. Jedes Item bekommt einen globalen Index, damit der Einsammelstatus zuverlässig gespeichert und wiederhergestellt werden kann. Auren und Effekte können sich an der Seltenheit orientieren und werden deterministisch gesetzt.

Gegner entstehen in Gegneräumen in Abhängigkeit von der Raumgröße. Sie werden kreisförmig um den Mittelpunkt platziert und bleiben zunächst inaktiv. Beim Betreten des Raums werden sie aktiviert und die Türen schließen. Jeder Tod reduziert einen Zähler. Spawnt ein Gegner Helfer, erhöht sich der Zähler wieder. Sobald der Zähler null erreicht, öffnen sich die Türen automatisch. Werte und Lebenspunkte werden pro Ebene skaliert, damit der Schwierigkeitsgrad mit dem Fortschritt wächst.

Im Bossraum platzieren wir zunächst Hindernisse innerhalb des Innenradius. Diese Objekte strukturieren den Raum, bieten Deckung und verhindern, dass Kämpfe im leeren Feld stattfinden. Der Boss steht je nach Konfiguration zentral oder verteilt sich bei mehreren Entitäten auf einen inneren Bereich. Beim Betreten schließen die Bosstüren. Nach dem letzten Treffer öffnen sie wieder. Flags für Bosssieg und geöffnete Bosstüren werden gesetzt und ein Ausgang erscheint an einer festen Position im Raum. Ist der Boss im Speicherstand bereits besiegt, wird beim Laden sofort der Ausgang erzeugt und die Türen bleiben offen. So bleibt die Ebene konsistent und der Spieler kommt ohne erneuten Kampf weiter.

In Minispielräumen erscheint ein Minispiel-Prefab am Raumzentrum. Die Auswahl ist über den Seed reproduzierbar. Die Drehung ist zufällig, die Höhe fest, damit die Interaktionszonen zuverlässig erreichbar sind. Hinweise erscheinen in der Nähe und verschwinden wieder, wenn der Spieler den Bereich verlässt.

### GameManager
Der GameManager liest den Seed und erzeugt daraus die Voronoi-Struktur. Anschließend baut er den Dungeon-Graphen, weist die Raumtypen zu, spawnt den Spieler und stellt den Speicherzustand wieder her. Dazu gehören besuchte Räume, die aktuelle Raum-ID, Türzustände im Bossbereich, aktive und zerstörte Wände, einsammelbare Items sowie die Ausrichtung von Spieler und Kamera.

Während des Spiels ermittelt der Manager den aktuellen Raum über die Distanz zum Mittelpunkt. Wechselt der Spieler in einen Nachbarraum, löst der Manager die passende Logik aus. In Gegneräumen werden Gegner aktiviert und die Türen geschlossen. Im Bossraum wird der Boss aktiviert und die Bosstüren schließen. In Minigameräumen stehen die Interaktionen sofort bereit.

Türen reagieren auf ereignisgesteuerte Aufrufe, wobei normale Türen und Bosstüren getrennt behandelt werden. Spawner für Items, Gegner, Boss und Minigames werden in einer festen Reihenfolge initialisiert. Dadurch funktioniert das Fortsetzen nach einem Laden ohne Nebeneffekte und ohne fehlende Referenzen.

### Speichern und Seed
Der gleiche Seed erzeugt die gleiche Punkteverteilung und damit die gleiche Voronoi-Struktur. Raum-IDs und Kanten-IDs bleiben stabil und bilden die Grundlage für die Speicherung. Besuchsstatus, aktuelle Raum-ID, Bosszustände, zerstörbare Wände mit Lebenspunkten, Itemaktivität sowie Position und Blickrichtung des Spielers werden gesichert und beim Laden wiederhergestellt.

Dekorationen wie Gras, Bäume und Felsen nutzen vom Hauptseed abgeleitete Salts. So sind sie reproduzierbar, ohne andere Kategorien zu beeinflussen. Materialien, Licht und Skybox werden ebenfalls deterministisch gewählt, damit ein Durchlauf konsistent bleibt.

### Implementierungsdetails
Voronoi und Delaunay ergänzen sich. Die Delaunay-Dreiecke liefern stabile Nachbarschaften, die Voronoi-Kanten definieren klare Raumgrenzen. Eine Türplatzierung in der Mitte eines Wandsegments sorgt für gleichmäßige Durchgänge und vermeidet doppelte Öffnungen an Knotenpunkten. Eine Mindestlänge für Türkandidaten verhindert zu enge Öffnungen, die sonst zu Kollisionen führen könnten.

Der garantierte Pfad vom Start zu einem Itemraum stellt sicher, dass frühe Ziele erreichbar sind. Zerstörbare Wände verändern Wege nur optional und bleiben durch den Speicherstand konsistent. Die Ereignissteuerung der Türen reduziert die Logik an den Objekten selbst auf das Umschalten von Collider und Sichtbarkeit.

Insgesamt bleibt die Umsetzung effizient und sorgt für eine nachvollziehbare, stabile Struktur des Dungeon-Graphs.

### Debug
Für Entwicklung und Tests können wir Zufallspunkte, Delaunay-Dreiecke, Voronoi-Kanten, Mittelsenkrechten, Zellzentren und den ermittelten Itempfad sichtbar machen. Kanten-IDs werden im Raum angezeigt, Türen tragen ihre Kanten-ID, und reine Wände sind entsprechend markiert. Für den Bossraum gibt es eine Ausgabe der Nachbarn und der verwendeten Türkanten.

Zur Visualisierung nutzen wir Gizmos, um Platzierungen und Logik direkt im Editor überprüfen zu können. So lässt sich leicht kontrollieren, ob die Generierung korrekt arbeitet und ob der Voronoi-Generator erwartungsgemäß funktioniert. Diese Ansichten helfen, Platzierung und Türlogik zu prüfen und Randfälle schnell zu erkennen.

![image_alt](https://github.com/haithameleuch/Projektarbeit_24_25/blob/main/Projektarbeit/Images/GizmoDebug.png?raw=true)

### Karte
Die Karte greift direkt auf den Dungeon-Graphen zu. Räume werden als Knoten mit ihrem jeweiligen Typ dargestellt, Verbindungen erscheinen als Linien. Besuchte Räume sind von unbesuchten zu unterscheiden, und der aktuelle Raum ist deutlich erkennbar. Die Blickrichtung des Spielers kann als Pfeil markiert werden.

Geöffnete Bosstüren werden als Zustand geführt. Da die Karte als Einblendung über dem laufenden Spiel liegt, bleibt die Welt aktiv und die Orientierung für den Spieler trotzdem klar.

### Tuning und Validierung
Dungeongröße und Anzahl der Voronoi-Punkte wachsen mit der Ebene. Mindestlänge für Türkandidaten, Grundwahrscheinlichkeit für optionale Türen, Sicherheitsabstände für Platzierungen sowie Mengen für Items, Gegner, Hindernisse und Deko sind konfigurierbar. Farben, Licht und Skybox werden aus dem Seed abgeleitet. Für Deko verwenden wir vom Hauptseed abgeleitete Salts, damit die Kategorien unabhängig voneinander reproduzierbar bleiben. Werte von Gegnern und Bossen werden pro Ebene skaliert, sodass der Schwierigkeitsgrad nachvollziehbar anzieht.

Die Validierung erfolgt zurzeit manuell und laufzeitnah. Dafür gibt es umfangreiche Sichtbarkeiten im Editor. Punkte, Delaunay-Dreiecke, Voronoi-Kanten, Mittelsenkrechten, Zellzentren und der berechnete Pfad vom Start zu einem Itemraum können eingeblendet werden. Türen tragen ihre Kanten-ID, reine Wände sind klar markiert. Für den Bossraum gibt es eine Ausgabe mit Nachbarn und verwendeten Türkanten. Mit festen Seeds lassen sich Konstellationen exakt nachstellen. So prüfen wir, ob der garantierte Pfad vom Start zu einem Itemraum tatsächlich begehbar ist, ob Türen nach Kämpfen und nach dem Laden korrekt öffnen und schließen, ob Besuchsstatus, aktuelle Raum-ID, zerstörbare Wände samt Lebenspunkten und Itemaktivität im Speicherstand stabil sind und ob der Wechsel der Räume zuverlässig erkannt wird. Zusätzlich testen wir bewusst dünne Zellen und sehr kurze Kanten, damit keine unbrauchbaren Durchgänge entstehen, sowie Gegner mit Helfern, damit der Türzähler erst bei null wirklich öffnet. Für den Bossraum prüfen wir Ausrichtung des Eingangs, Schließen beim Betreten, Öffnen nach dem Sieg und das Erscheinen des Levelausgangs.

Insgesamt entsteht aus der Voronoi-Geometrie eine nachvollziehbare Levelstruktur. Der Dungeon-Graph verknüpft Räume, Türen und Wände mit klaren Regeln, der Innenradius hält Platzierungen sauber, und der GameManager verbindet Generierung, Spawner, Ereignisse und Speicherung zu einem konsistenten Ablauf, der sich reproduzieren lässt und trotzdem bei jedem Durchlauf frisch wirkt.

## Gegner-KI und Kampfmechaniken

Wir haben im Rahmen der Entwicklung insgesamt 8 Gegnertypen konzipiert, nämlich Nahkampf-, Fernkampf- und Kombinationsgegner. Diese wurden einerseits mithilfe der ML Agents-Bibliothek und verstärktem Lernen trainiert, wie wir in den folgenden Kapiteln erläutern werden, und andererseits haben wir bereits trainierte Modelle kombiniert, um neue Gegnertypen mit kombinierten Fähigkeiten zu entwickeln.

Die Enemy-Typen sind:
![image_alt](https://github.com/haithameleuch/Projektarbeit_24_25/blob/main/Projektarbeit/Images/GhostEnemys.png?raw=true)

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
![image_alt](https://github.com/haithameleuch/Projektarbeit_24_25/blob/main/Projektarbeit/Images/ShooterForward.png?raw=true)
![image_alt](https://github.com/haithameleuch/Projektarbeit_24_25/blob/main/Projektarbeit/Images/ShooterSide.png?raw=true)

Der „Shooter“ ist ein unbeweglicher und stationärer Gegner, dessen Bewegungsmöglichkeiten durch einen Rigid Body eingeschränkt sind und der den Spieler mit gezielten Projektilangriffen bekämpft. Zu seinen Steuerungsmöglichkeiten gehört die horizontale Drehung, um sich auf den Spieler zu orientieren. Das Netzwerk verwendet den Richtungsvektor zum Spieler, das Leben des Spielers und den Winkel zum Ziel als Eingaben. Die Aktionen umfassen sowohl kontinuierliche Drehbewegungen als auch eine diskrete Schlussaktion.  
Die Projektilmechanik nutzt Object-Pooling, um die Berechnungseffizienz zu erhöhen und eine Abkühlzeit von 0,5 Sekunden zwischen den Schüssen zu implementieren. Die Genauigkeit der Angriffe wird durch die exakte Ausrichtung des Schusspunkts bestimmt. Das Belohnungssystem ist so konzipiert, dass präzises Zielen und das Besiegen des Spielers positiv verstärkt werden, während ineffiziente Aktionen, wie z. B. Zeitverschwendung, negativ bewertet werden.

#### Drone
![image_alt](https://github.com/haithameleuch/Projektarbeit_24_25/blob/main/Projektarbeit/Images/Drone.png?raw=true)

Eine weitere Variation des Shooters ist die „Drohne“, ein fliegender Gegner, der nach denselben Methoden wie der Shooter operiert, jedoch zusätzlich in der Lage ist, in großer Höhe zu agieren. Die Drohne kann ihre Position im dreidimensionalen Raum kontinuierlich anpassen und den Spieler mit gezielten Projektilangriffen angreifen. 

---

### Boss-Gegner

![image_alt](https://github.com/haithameleuch/Projektarbeit_24_25/blob/main/Projektarbeit/Images/Spawnling1.png?raw=true)
![image_alt](https://github.com/haithameleuch/Projektarbeit_24_25/blob/main/Projektarbeit/Images/Spawnling2.png?raw=true)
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

![image_alt](https://github.com/haithameleuch/Projektarbeit_24_25/blob/main/Projektarbeit/Images/ReinforcementLearning.png?raw=true)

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
![image_alt](https://github.com/haithameleuch/Projektarbeit_24_25/blob/main/Projektarbeit/Images/Glyph.png?raw=true)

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


## Items
Die Items sind Gegenstände, die im Dungeon verteilt werden und dem Spieler bestimmte Vorteile verschaffen können oder essentiell für den Fortschritt sind.
### Allgemeines:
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

### Equipment:
Die erste Unterklasse ist das Equipment. Das Equipment erhält, neben den von der Item-Klasse geerbten Werten, noch eine Liste von Floats, die die Erhöhung der Stats angibt und einen Integer-Wert zwischen 0 und 5, dieser gibt an, wo die Ausrüstung angelegt wird. Die „Use“-Methode dieser Klasse ist für das Ausrüsten und Ablegen der Gegenstände verantwortlich und die damit einhergehende Erhöhung oder Reduzierung der Stats.
Beim Equipment ist die Spitzhacke als besonderes Item noch hervorzuheben, weil sie es ermöglicht, bestimmte Wände innerhalb des Dungeons zu zerstören, um so neue Wege und Räume zu erreichen. Teilweise ist es so, dass die Spitzhacke essentiell zum Fortschritt ist, weil der Raum mit dem Boss-Schlüssel ohne Tür generiert werden kann.

### Boss-Schlüssel:
Die zweite Unterklasse ist der Boss-Schlüssel. Dieser erhält keine neuen Werte, aber er implementiert in seiner „Use“-Methode die Logik, um den Bossraum zu öffnen und dabei verbraucht zu werden.

### Consumables:
Die dritte Unterklasse sind die Consumables. Sie repräsentieren alle Items, die der Spieler benutzt, um einen oder mehrere Stats aufzufüllen. Dazu erhalten die Consumables einen Integer, der bestimmt, welcher Stat erhöht wird, und einen Float, der über die Menge entscheidet, die dem Stat hinzugefügt wird. Ähnlich wie beim Boss-Schlüssel wird durch die „Use“-Methode hier das Item verbraucht, aber anstatt eines Raumes zu öffnen, ist hier die Logik zum Erhöhen der Stats zu finden.

### Glyphs:
Die vierte und letzte Unterklasse ist die Glyphs-Klasse. Diese Klasse implementiert keine Funktion für die „Use“-Methode und erhält keine neuen Werte. Sie dient lediglich als Daten-Klasse für die Glyphen des Minispiels. So ist es möglich, dass der Spieler die Glyphen in der Spielwelt finden und beim Minispiel zeichnen und damit verlieren kann.

## Saving-System
Das Saving-System basiert auf einer zentralen Datenstruktur namens SaveData, die den gesamten Spielfortschritt speichert und vom SaveSystemManager bereitgestellt wird. In SaveData liegen der Seed für die prozedurale Erzeugung und die aktuelle Ebene, außerdem der Dungeonzustand mit aktueller Raumkennung, Besuchsflags für alle Räume, dem Öffnungszustand der Boss-Tür und einem Flag für den abgeschlossenen Bosskampf. Zerstörbare Wände erhalten fortlaufende Indizes, zu jedem Eintrag sichern wir Aktivität und Trefferpunkte. Für die Minispiele halten wir je ein Flag, ob die Aufgabe bereits gelöst wurde. Zum Spielerzustand speichern wir Position, Blickrichtung des Spielers und Blickrichtung der Kamera sowie zwei Listen für aktuelle und maximale Charakterwerte. Sammelbare Welt-Items verwalten wir über eine boolesche Liste, damit eingesammelte Objekte nach dem Laden nicht erneut erscheinen. Inventar und Ausrüstung liegen als feste Felder mit ItemInstance vor und werden vom SaveSystemManager bei Bedarf in ein vier-mal-fünf Raster für das Inventar und ein drei-mal-zwei Raster für die Ausrüstung übersetzt und beim Speichern wieder in die Arrays zurückgeführt.

Die Ablage erfolgt als JSON in einer Datei namens save.json im persistenten Datenordner der Engine. Der SaveSystemManager lädt diese Datei beim Start, deserialisiert sie mit JsonUtility und stellt das SaveData-Objekt global zur Verfügung. Existiert noch kein Spielstand, wird ein neuer Datensatz angelegt. Der GameManagerVoronoi liest zuerst den Seed, erzeugt damit den Dungeon und überträgt die gespeicherten Besuchsmarken auf die Räume. Passt die Länge der Besuchsliste nicht zur neuen Dungeon-Größe, wird die Liste neu initialisiert und der Startraum als besucht gesetzt. Beim Raumwechsel schreibt der Manager die neue Raumkennung und die Besuchsmarke zurück. Wird die Boss-Tür mit dem Schlüssel geöffnet, setzt der Manager das entsprechende Flag und nach dem Sieg das Flag für den abgeschlossenen Bosskampf, sodass beim nächsten Laden die Boss-Türen sofort wieder öffnen und der Level-Exit erscheint. Zerstörbare Wände und Items lesen beim Erzeugen ihren Index, prüfen ihren gespeicherten Zustand und aktualisieren beim Treffer oder beim Einsammeln die Einträge. Für einen neuen Durchlauf erzeugt StartNewRun einen frischen Spielstand mit Startwerten. Beim Wechsel auf die nächste Ebene erhöht AdvanceLevel die Ebenenzahl, setzt einen neuen Seed und leert alle pro Ebene relevanten Felder wie besuchte Räume, Zustände der zerstörbaren Wände, Item-Aktivität und Minispiel-Flags, während Inventar und Ausrüstung erhalten bleiben. Zugriffe auf Listen sind gegen ungültige Indizes abgesichert und erweitern die Strukturen bei Bedarf, damit neue Einträge sicher gespeichert werden.

![image_alt](https://github.com/haithameleuch/Projektarbeit_24_25/blob/main/Projektarbeit/Images/UMLSavingSystem.png?raw=true)

## Alternativen und Entscheidungen

### Spielengine
Eine Spielengine ist eine Software und zugleich Framework, welche den Entwicklern einige Programmier- & Handhabungsaufgaben abnimmt. Sie bietet in der Regel eine Benutzeroberfläche, um Objekte oder Skripte direkt an andere Objekte oder Skripte anzuhängen oder zu übergeben. In manchen Bereichen dieser Engines wird visual scripting ermöglicht, was meist keine direkten Programmierkenntnisse benötigt, sondern durch Bausteine und die Verknüpfung dieser werden Programme oder Skripte erstellt. Zur Auswahl an Spielengines standen für uns die Unity und Unreal Engine.

#### Unity
Die Spielengine, die von Unity Technologies entwickelt wird, heißt Unity. Diese Engine verwendet die Programmiersprache C# und bietet auch begrenztes visual scripting an, meist aber für Shader. Sie ist kostenlos verfügbar, solange man sie im nicht-kommerziellen Bereich verwendet oder als Schüler und Student. Ansonsten müssen Lizenzgebühren bezahlt werden, dieses System ist umfangreicher aufgestellt, ist aber für unseren Fall nicht von Bedeutung. Gleichzeitig kommt die kostenpflichtige Variante auch mit weiteren Funktionsumfängen, die für unseren Anwendungsfall aber nicht notwendig sind. Anwendung findet sie in vielen Spielen, meist von unabhängigen Entwicklern. Einige Gruppenmitglieder haben bereits vor Projektstart Erfahrung mit dieser Engine sammeln dürfen.

#### Unreal Engine
Epic Games Spielengine nennt sich Unreal Engine. Diese Firma entwickelte auch Spiele, wie Fortnite oder Rocket League. Diese Engine findet auch dort direkt Anwendung, wodurch diese von der entwickelnden Firma direkt auf die Anwendung erprobt wird. Die Programmiersprache hier ist C++, allerdings ist hier auch die Möglichkeit komplett darauf zu verzichten und alles mit Hilfe von visual scripting. Die Community hier ist kleiner als die von Unity, vermutlich aufgrund der Programmiersprache C++. Hier werden Lizenzgebühren erst ab einem Umsatz von 1 Millionen US-Dollar fällig in Höhe von 5%. Mit dieser Engine hatte keiner bisher gearbeitet.
 
#### Entscheidung
Wir haben uns aufgrund der Vorerfahrung von einigen Gruppenmitgliedern für die Unity Engine entschieden, da dies die Einarbeitungszeit abnimmt und gleichzeitig den unerfahrenen Gruppenmitgliedern Unterstützung geboten werden kann. 

### Projektvorgehensmodell
Zu Beginn haben wir uns kurz über die Möglichkeit zwischen agilen und iterativen Vorgehen beraten und sehr schnell auf den gemeinsamen Nenner gekommen, dass wir agil vorgehen wollen, da diese Varianten in der Industrie verwendet werden.
 
#### Scrum
Bei Scrum gibt es Sprints, die zeitlich terminiert sind, in der Regel dauern diese 2 bis 4 Wochen an. Aufgaben werden über einen Backlog gepflegt, welcher einen Aufgabenkatalog darstellt, die es zu erledigen gilt bis zum Ende des Projekts oder eines Zyklus des Produkts. und aus welchem die Aufgaben für den Sprint definiert werden. Täglich finden auch 15 minütige Meetings statt, die zur Besprechung von möglichen Schwierigkeiten oder Problemen der Aufgaben dienen. Man versucht hier die Planung von Aufgaben maximal in der Größe eines Sprints zu halten, damit diese schaffbar sind. Sind diese zu groß, werden sie weiter unterteilt. Diese Variante eignet sich sehr gut bei großen, komplexen und langfristigen Projekten, auch für die kontinuierliche Produktentwicklung, solange das Ziel ist den Prozess effizienter zu gestalten.

#### Kanban
Aufgaben werden bei Kanban ebenfalls mit einem Backlog gepflegt, allerdings gibt es hier keine festgelegten Sprints, sondern es werden Aufgaben wie bei einer To-Do-Liste abgearbeitet. Dabei werden sie zu Beginn aus dem Backlog herausgenommen, sobald man diese anfängt zu bearbeiten und verschiebt diese je nach Organisation weiter, je weiter der Fortschritt der Aufgabe voranschreitet. Standard oder Minimum sind dabei Bearbeitung und Erledigt als Zustände, die durch Spalten am Kanbanboard, dem “Schwarzen Brett” der Aufgaben, dargestellt werden. Die erste Spalte ist dabei der Backlog, aus dem immer die Aufgaben herausgenommen werden. Dieses Vorgehen eignet sich gut für Support- und Wartungsteams, aber auch für die Produktentwicklung. 

#### Scrumban
Scrumban setzt sich aus den Worten Scrum und Kanban zusammen und will die Vorteile aus beiden Modellen vereinen: die Flexibilität durch das Board von Kanban und die Grundfunktionen von Scrum. Es gibt auch ein Schwarzes Brett wie bei Kanban, das ebenfalls individuell erweitert werden kann, also gibt es keine Unterschiede dahingehend. Verwendet wird Scrumban gerne von Startups verwendet oder für die Produktentwicklung.

#### Entscheidung
Am Ende des Tages kann man sich für jedes Vorgehensmodell entscheiden, da dort der Teufel im Detail liegt. Jedes Team hat seine Eigenheiten im Vorgehen, weil jedes Team andere Bedürfnisse und Menschen hat, somit gibt es exakte Varianten, wie Sand am Meer. 
Wir haben uns allerdings für Scrumban entschieden, da es eben für Startups und somit auch für kleinere Teams gut geeignet ist. Gleichzeitig wollten wir auch keine täglichen Meetings haben, da das unseren Rahmen sprengen würde und man vermutlich nicht täglich am Projekt arbeiten würde, im Gegensatz zu einer Vollzeitstelle in der Wirtschaft.
 
### Versionsverwaltungssystem
Versionierungssysteme sollen die Entwickler unterstützen, kollaborativ an einem Projekt arbeiten zu können, um somit die Effizienz zu steigern. Bei den Varianten gibt es verschiedene Herangehensweisen. Beide folgenden Optionen sind freie Software und uneingeschränkt nutzbar.

#### Git
Git ist ein verteiltes Versionierungsverwaltungssystem, das am meisten in der Wirtschaft verwendet wird. Es erlaubt, eine Kopie des gesamten Projekts auf dem eigenen Gerät zu speichern, ohne Einschränkungen hinsichtlich der Schreiberlaubnis zu haben. Es verfolgt Änderungen anhand der Inhalte der Dateien. Man kann es über die Kommandozeile bedienen oder über eine Benutzeroberfläche, dafür gibt es verschiedene Möglichkeiten und explizite Software, welche die Bedienung erleichtern soll. Einige Gruppenmitglieder haben bereits vor Projektstart Erfahrung mit Git sammeln dürfen.

#### SVN
SVN ist ein zentrales Versionierungsverwaltungssystem. Alle Benutzer können auf das Projekt zugreifen. Hier werden Änderungen über die Dateien selbst aufgenommen, das bedeutet, dass nicht allein der Inhalt, sondern die Änderung von Dateien anhand des Pfades gespeichert werden. Daraus resultiert, dass der erste Benutzer, der eine Datei bearbeitet, diese blockiert, bis seine Änderungen veröffentlicht wurden im zentralen Projekt. Erst dann kann jemand anderes die Datei verändern. Auch hierfür gibt es Benutzeroberflächen, die einem die Bedienung angenehmer gestalten.

#### Entscheidung
Ähnlich zu der Wahl bei der Spielengine, haben wir bei dem Versionierungsverwaltungssystem für die bereits bekannte Variante entschieden, da noch nicht alle Mitglieder Erfahrungen mit dem kollaborativen Arbeiten sammeln durften über ein solches System. Ein weiterer Aspekt war die aktuelle Anwendung in der Industrie, deshalb fiel die Entscheidung hier auch sehr schnell und leicht auf Git. 