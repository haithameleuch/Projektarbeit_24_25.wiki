## Technische Probleme
### Unsaubere Delaunay-Triangulierung
Bei einer Delaunay-Triangulierung wurde im Kapitel Dungeon-Generierung geschrieben, dass ein Delaunay Dreieck als verletzt gilt, wenn ein Punkt, der nicht zum Dreieck gehört, in dessen Umkreis liegt. Es kann aber von Nöten sein, dass diese Definition so erweitert wird, dass ein Punkt, der genau auf dem Umkreis liegt, nicht als innerhalb gilt und deshalb eine valide Delaunay-Triangulierung liefert. Siehe im Beispiel:

![image_alt](https://github.com/haithameleuch/Projektarbeit_24_25/blob/main/Projektarbeit/Images/Unsaubere_Delaunay.PNG)


In diesem Bild sieht man in Schwarz ein Quadrat zur Begrenzung und die Linien, die das Voronoi-Diagramm liefern würde. In Rot ist ein Dreieck der Triangulierung zu sehen, in Blau ein zweites. In Grün wird der Umkreis der beiden Dreiecke gezeigt, da beide denselben Umkreismittelpunkt besitzen. Dadurch liegt immer ein vierter Punkt auf dem Umkreis, was eigentlich nicht erlaubt ist, aber oftmals hingenommen wird. Ohne diese Heuristik wäre es sehr komplex gewesen, bei zufällig platzierten Punkte zu garantieren, dass eine Triangulierung überhaupt möglich ist.

### Verlängern der äußeren Voronoi-Kanten
Das Verlängern der Kanten im Voronoi-Diagramm Richtung Unendlich erwies sich als sehr schwieriges Problem. Es kam zum Problem, wenn der Umkreismittelpunkt außerhalb des Dreiecks lag, weil dann die Kante in die falsche Richtung verlängert wurde.Einige der ersten Versuche haben einige Probleme gelöst aber nach kurzer Zeit und bestimmten Punkteverteilungen traten Fehlgebildete Kanten auf. Nach viel Zeit und Gedanken ist dann aber die Lösung gefunden worden. Der Kerngedanke wird in dieser Zeichnung deutlich:

![image_alt](https://github.com/haithameleuch/Projektarbeit_24_25/blob/main/Projektarbeit/Images/Loesung_Voronoi.PNG)

Wir sehen das Dreieck in Schwarz und die Mittelsenkrechte in Blau. Die beiden roten Punkte liegen auf der blauen Geraden, einer der Punkte liegt im Dreieck, der Andere liegt außerhalb des Dreiecks. Wir nehmen dann die Richtung vom Mittelpunkt der Dreiecksseite zu dem Punkt, der außerhalb des Dreiecks ist, gehen dann aber vom Umkreismittelpunkt aus in diese Richtung. Zunächst wird die Kante sehr lang gemacht, um auf jeden Fall die Dungeon-Grenze zu berühren. Danach wird die Kante auf den Schnittpunkt mit der Dungeon-Grenze gekürzt.

### Voronoi Kanten falsch generiert:
Einige Kanten des Voronoi-Diagramms sind in die falsche Richtung generiert worden. Auch wenn der Fall sehr selten aufgetreten ist, haben wir versucht, das Problem zu finden und zu lösen. Das Problem war relativ schnell gefunden und gelöst. Das Problem war, dass bei den Vergleichen in der Point- und Edge-Klasse die genaue Äquivalenz überprüft wurde. Das ist bei Floats ein Problem, da immer Rundungsfehler auftreten können. Deshalb existiert in C# eine Methode, die zwei Floats vergleicht auf Basis einer kleinen Grenze, ab wann zwei Zahlen ungefähr gleich sind.

### Spieler Kamera laden
Bei der Speicherung der Rotation der Spieler Kamera entstand das Problem, dass die Kamera teilweise nicht richtig rotiert wurde. Das Problem tauchte aber nicht auf jedem Gerät gleichmäßig auf, sondern am schlimmsten auf Windows-Rechnern und sehr wenig auf Linux- und Mac-Rechnern. Das Problem bestand in den Ladezeiten der Szene. Die Windows Rechner benötigen generell mehr Zeit. Dadurch wurde das Kamera-Skript bereits geladen und es war möglich, die Kamera schon zu bewegen, ohne dass das Spiel geladen wurde. Gelöst wurde das Problem, indem das Kamera-Skript erst nach Abschluss des Ladevorgangs aktiviert wird.

### Gebrochene Referenzen
Gegen Ende haben wir die Ordnerstruktur aufgeräumt und dabei Ordner und Skripte umbenannt sowie Assets in neue Bereiche verschoben. Dadurch änderten sich an mehreren Stellen GUIDs und Klassennamen und Unity konnte Referenzen in Szenen, Prefabs und ScriptableObjects nicht mehr auflösen. In der Folge erschienen fehlende Komponenten und leere Felder, Türen und Spawner verloren ihre Verknüpfungen und einzelne Manager ließen sich nicht mehr instanziieren. Wir haben alle betroffenen Szenen und Prefabs geöffnet, fehlende Skripte ersetzt, Referenzen zu Prefabs, ScriptableObjects und Events neu gesetzt und anschließend einen klaren Ablauf festgelegt. Verschieben und Umbenennen erfolgt nur noch im Unity Editor, Meta Dateien bleiben im Versionskontrollsystem erhalten, Klassen werden immer zusammen mit dem Dateinamen umbenannt und größere Änderungen werden in kleinen Schritten mit Zwischenläufen vorgenommen. So lassen sich gelöste Referenzen zuverlässig wiederherstellen und erneute Ausfälle vermeiden.

## Was wir daraus gelernt haben
