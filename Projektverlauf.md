# Sprint 1
**_(18.10.2024 - 13.11.2024)_**

Dieser Sprint markiert die Zusammenführung der Gruppe und den offiziellen Start der Projektgruppenarbeit. 

## Ziele:
* Grundlegende Diskussion und Abstimmung hinsichtlich verwendeter Technologien (Unity vs Unreal, Git vs SVN) durchführen
* Abstimmung welches Vorgehen im Projektmanagement 
* Vereinbarkeit von regelmäßigen Meetings auf einheitliche Zeiträume
* Abgleichung von präferierten Aufgabenbereichen und bisheriger Kenntnisstände
 
## Ergebnisse:
Zuerst haben grobe Absprachen stattgefunden, wie in welchem Bereich Präferenzen liegen zu arbeiten, bisheriger Kenntnisstand und weiteres.  

Wir hatten uns zu Beginn darauf geeinigt, dass Meetings samstags von 9 bis 10 Uhr oder mittwochs zwischen 13 und 14 Uhr oder ab 21 Uhr stattfinden können.  

Ebenfalls ist eine Einigung zustande gekommen hinsichtlich des Vorgehens im Projektmanagement. Durch die Industrieerfahrung einiger Gruppenmitglieder konnte hier sowohl auf Wissen aus der Praxis, als auch auf Vor- und Nachteile von Vorgehen zurückgegriffen werden. Prinzipiell standen agile, als auch iterative Verfahren, wobei schnell klar war, dass es agiles Vorgehen werden sollte, da diese in der Praxis verwendet werden. Hier fiel die Entscheidung auf Scrumban mit Sprints von zweiwöchiger Dauer inklusive eines Backlogs. Aufgaben sollten in der Regel innerhalb eines Sprints erledigt werden können und ein Meeting stellt sowohl den Beginn eines neuen Sprints, als auch das Ende des vergangenen Sprints dar.  

Im Bereich der zu verwendenden Technologien haben wir uns für die Unity Engine und bei der Auswahl der Versionierung konnten wir uns für Git mit der zugehörigen Plattform GitHub einigen.
***
# Sprint 2
**_(14.11.2024 - 29.11.2024)_**
## Ziele:
* Einarbeitung in Unity mit Hilfe von Youtube Tutorials und oder kleiner eigener Ideen um Vertrauen in die Engine, als auch die Verwendung dieser zu schaffen

## Ergebnisse
Dieser Sprint war für die Einarbeitung in Unity gedacht, um sich mit der Benutzeroberfläche, einiger grundlegender Konzepte und kleiner Tricks und Kniffe vertraut zu machen. 
***
# Sprint 3
**_(30.11.2024 - 13.12.2024)_**
## Ziele: 
* Festlegung eines Projektleiter
* weiteren Branch als Zwischenstufe zwischen Entwicklungsstand & main anlegen, um Versionierung zu verfeinern und immer eine funktionierende Version verfügbar zu haben
* weiterführende Einarbeitung in Unity
* grundlegende Struktur des Projekts in Unity erstellen
* Erstellung des Projekts auf GitHub
* Steuerungsmöglichkeit des Spielers
* Dungeongenerierung mit vorgefertigten Räumen

## Ergebnisse: 
Ein Projektleiter wurde gefunden, der die Kommunikation nach außen hin durchführt und innerhalb der Gruppe Termine organisiert. 

Es wurde ein neuer Branch development angelegt, welcher mit einer Pflicht zum Erstellen eines Pull Requests ausgestattet wurde. Diese Pull Requests müssen genehmigt werden, um auf den development Branch Änderungen hinzufügen zu können. 

Das Projekt wurde in Unity erstellt und auf GitHub angelegt. Ebenfalls wurden die Steuerungsmöglichkeiten für den Spieler eingebaut, sodass er zwischen einer Top-Down-Perspektive und einer Third-Person-Ansicht wechseln konnte. Es wurde auch ermöglicht, den Spieler mittels der Tasten W, A, S & D zu bewegen und mit Leertaste Projektile abfeuern. 
***
# Sprint 4
**_(14.12.2024 - 27.12.2024)_**
## Ziele:
* Aufgabenerstellung mit Beschreibung, Priorität und Größe
* Zuweisung der Aufgaben und Abarbeitung dieser kleineren einführenden Aufgaben
* Erstellung eines Canvas, um Nutzer Zahlen schreiben lassen zu können
* Erkennung von handgeschriebenen Zahlen mit Hilfe von KI
* Einfaches Lebenspunkte-System mit Darstellung der Lebenspunkte des Spielers
* Zufällige Platzierung von Gegenständen
* Korrektur des Verhaltens der schießbaren Projektile des Spielers
* Einfaches Inventarsystem
* Aufsammeln von Gegenständen
* Einführung von Raumtypen

## Ergebnisse:
Wir hatten zu Beginn des Sprints klar definierte Aufgaben erstellt und diese zugewiesen an entsprechende Personen. 

Es wurde ein Canvas zum Schreiben von Zahlen eingefügt und diese konnte mit einer KI ausgelesen und geprüft werden. 

Ein rudimentäres Lebenspunkte-System hat Einzug in das Projekt gefunden mit Hilfe einer Managerklasse. Man hat die Anzahl der Lebenspunkte mit einer Zahl in der Konsole lesen können. 

Es wurden die Raumtypen Enemy, Normal, Items, Minigame und Boss eingeführt.

Die Gegenstände wurden in einem Raster zufällig innerhalb eines Raums vom Items Typ platziert, hatten eine zufällige Rotation um die Y-Achse und konnten aufgehoben werden.

Das Inventarsystem wurde eingebaut und konnte mit der I-Taste geöffnet werden.

Eine Korrektur am Projektilverhalten hat stattgefunden, sodass diese immer geradeaus in Blickrichtung des Spielers fliegen. 
***
# Sprint 5
**_(28.12.2024 - 10.01.2025)_**
## Ziele:
* Erstellung weiterführender Aufgaben
* Gegner fügt Spieler Schaden zu
* Spieler fügt Gegner Schaden zu
* Erstellung von Raumvorlagen
* Verwalten des aktuellen Raumes
* Entfernen von Gegenständen aus dem Inventar
* Verwenden eines Gegenstandes hinsichtlich zukünftig geplanter Gegenstände wie Heilungstränke
* Interactable Interface erweitern 
* wiederholbare Interaktionen 
* wenn man Interaktionstrigger-Bereich verlässt
* Zuweisung der weiterführenden Aufgaben
* Diskussion über die Verwendung von Raycasts mit anschließender Entscheidung

## Ergebnisse:
Wenn ein Gegner mit dem Spieler kollidiert, wird diesem Schaden zugefügt und somit seine Lebenspunkte reduziert. Sollte ein Spieler einen Gegner mit seinen Projektilen treffen, so erleiden diese ebenfalls Schaden und werden besiegt und aus der Szene entfernt.

Es wurden Raumvorlagen, orientiert an ihren Typen, mit Hilfe von ScriptableObjects hinzugefügt.

Im GameManager Skript wurde der aktuelle Raum gespeichert, dargestellt und sogar nachverfolgt, in welcher Art von Raum der Spieler gerade ist.

Der Spieler kann nun aus dem Inventar Gegenstände entfernen, die final entfernt sind, und kann Gegenstände innerhalb seines Inventars benutzen auf rudimentärer Ebene. 

Das Interface IInteractable hat die Methoden OnExit und ShouldRepeat bekommen, um Interaktionen wiederholbar machen zu können und Verhalten abbilden zu können, das geschehen soll beim Verlassen des Triggerbereichs des Interaktionselements.
***
# Sprint 6
**_(11.01.2025 - 07.02.2025)_**
## Ziele:
Interaktions-Hinweis in der Nähe des Canvas
Tür-Aktion abhängig vom Minispiel-Status
Aktualisierung des Frameworks für die Erstellung von Benutzeroberflächen
Aufsammeln von Items mit einer Anzahl von 0
Erstellen von Item Vorlagen
Zufällige Auswahl eines Gegenstandes aus Liste

## Ergebnisse:
Wenn der Spieler in die Nähe eines Minispiel-Canvas kommt, bekommt er einen Hinweis, dass er die G-Taste drücken muss, um damit zu interagieren und eine Kamerafahrt zum Minispiel Canvas auszulösen.

Betritt man einen Minispielraum werden die Türen geschlossen und erst geöffnet bei erfolgreicher Absolvierung dieser. 

Das Framework zur Erstellung von Benutzeroberflächen wurde von Unitys eigenem Framework auf UIToolkit umgestellt.

Es wird verhindert, dass Items mit einer Menge von 0 aufgehoben werden können.

Es sind Itemvorlagenobjekte erstellt worden, die Anzeigebilder, Wahrscheinlichkeiten und geometrische Primitive bekommen haben zur einfachen Darstellung.

Eine Verteiler-Klasse wurde erstellt, die eine Liste von Objekten beliebigen Typs entgegennimmt, deren Erscheinungswahrscheinlichkeiten normalisiert und bei Aufrufen der Methode GetRandomElement einen bestimmten Gegenstand zufällig zurückgibt. 

Aufgrund der anstehenden Klausurphase haben sich die Gruppenmitglieder dazu entschieden, sich einmal pro Monat zu treffen.
***
# Sprint 7
**_(08.02.2025 - 07.03.2025)_**
Wir mussten uns neu organisieren, weil uns ein Gruppenmitglied auf eigenen Wunsch hin verlassen hat. Daraufhin haben wir diesen Sprint dazu genutzt, ein Lastenheft zu schreiben, um für uns klare und messbare Ziele zu formulieren. 
***
# Sprint 8
**_(08.03.2025 - 03.04.2025)_**
Ziel dieses Sprints war es, gemeinsam die Aufgaben zu besprechen, zu beschreiben und zu verteilen an die jeweiligen Gruppenmitglieder. Dies konnten wir zum Ende des Sprints als Ergebnisse vorweisen. 
***
# Sprint 9
**_(04.04.2025 - 17.04.2025)_**
## Ziele:
* Erstellung der Aufgaben aus Lastenheft
* Versehung der Aufgaben mit Priorität und geschätzter Größe
* Einteilung der Gruppenmitglieder in primäre Aufgabengebiete 
* Initiale Diskussion zu Speicherung des Spielzustandes

## Ergebnisse:
Alle Aufgaben, die im Lastenheft aufgeführt wurden, wurden ins Kanban Board gepflegt mit Priorität und geschätzter Größe. 

Es wurde eine initiale Diskussion darüber geführt, wie man unser Spiel speichern kann, um Fortschritt zu speichern. Dabei ist aufgefallen, dass wir einen Seed brauchen, um bei unseren randomisierten Vorgehen Determinismus zu gewährleisten. 
***
# Sprint 10
**_(18.04.2025 - 08.05.2025)_**
## Ziele:
* Verschiedene Shader einbauen um visuelle Erscheinung zu verbessern
* Einbindung erster verschiedener Gegnertypen
* Erstellung des Dungeons nach dem Prinzip eines Voronoi-Diagramms

## Ergebnisse:
Wellen, Vertex-Displacement und Voronoi Shader wurden in das Projekt eingefügt und für die spätere Verwendung vorbereitet. 

Das Paket ML-Agents wurde in das Projekt eingebunden und in einer Testszene verwendet mit zwei verschiedenen Gegnertypen, welche beide den Spieler verfolgen. Einer simpel, ohne Hindernisse umgehen zu können und der andere kann Hindernisse überwinden. Dritter Gegnertyp ist in Arbeit

Die Grundlegende Strukur der neuen Dungeon-Generierung wurde gelegt, welche noch kleine Unregelmäßigkeiten aufweist in der Kantengenerierung.
***
# Sprint 11
**_(09.05.2025 - 21.05.2025)_**
## Ziele:
* Einbauen eines Pausemenüfensters
* Einbauen eines Startbildschirms für das Spiel
* Korrektur der Dungeongenerierung
* Setzen von Türen in Dungeonmauern
* Erhöhung der Wartbarkeit des Codes der Dungeongenerierung
* Speicherung des Seeds für die Initialisierung bei Verwendung von zufälligen Werten

## Ergebnisse:
Um das Spiel zu speichern, einen bisherigen Spielstand zu laden oder das Spiel sogar zu verlassen, wurde ein Pausemenüfenster implementiert. Hierfür wurde eine Klasse UIManager erstellt, welcher die generelle 2D-Benutzeroberfläche steuern soll. Hinzu kam ein ButtonManager welcher die Buttoninteraktionen mit dem Pausemenü ermöglicht, aber noch keine Auswirkungen hatte, außer Konsolenausgaben zu senden. Der UIManager hat auch die Eingabe des Spielers unterbunden, sodass man nicht die Spielszene beeinflusst, während man im Pausemenü ist.

In einer neuen Szene wurde ein Startbildschirm eingebaut, welcher die Spielszene laden soll, sobald auf den entsprechenden Button geklickt wird. 

Es ist während der Entwicklung der Dungeongenerierung aufgefallen, sollten Umkreismittelpunkte der Dreiecke im Voronoi-Diagramm außerhalb der Mauern der Grenzen erzeugt werden, so wurden die Wände länger gezogen, als notwendig. Dieses Verhalten wurde korrigiert.

Damit das Vorankommen des Spielers gewährleistet wird in der neuen Variante der Dungeongenerierung, werden Türen in der Mitte der gezogenen Mauern gesetzt.

Um der erschwerten Wartbarkeit des Codes der Dungeongenerierung entgegenzuwirken, wurde das Prinzip ein wenig abstrahiert und eine Datei mit dem Namen DungeonGraph erstellt, welche einen Graph anhand der Punkte des Voronoi Diagramms erstellt und somit die Berechnung des Diagramms an sich ausgelagert wurde. 

Für die Reproduzierbarkeit von der Erstellung des Dungeons und anderer Generierungen mithilfe von zufälligen Werten wurde ein globaler Wert angelegt und gespeichert, der die Zufallsverteilung initialisiert. 
***
# Sprint 12
**_(22.05.2025 - 05.06.2025)_**
## Ziele:
* Visuelle Darstellung der Gegner
* Verschiedene Varianten von Gegnern
* Hinzufügen eines weiteren Minispiels
* Nachverfolgung von besuchten Räumen bei neuer Dungeongenerierung
* Türschließmechanismus für Raumtypen
* Überarbeitung Inventar Benutzeroberfläche
* Ausrüstung hinzugefügt
* Hinzufügen von Spitzhacke als Gegenstand
* Steuerung der Raumzahl

## Ergebnisse:
Die Gegner haben abhängig von ihren Typen entsprechende 3D-Modelle bekommen, um diese besser unterscheiden zu können, wenn diese verwendet werden. 

Es wurden neue Varianten von Gegnertypen eingebunden, Big Stalker und Shooter. 

Die Glyphenerkennung wurde als ein weiteres Minispiel eingebunden. Hier geht es darum, eine Glyphe auf ein Canvas zu zeichnen und von einer KI einschätzen zu lassen, ob diese korrekt wiedergegeben wurde. 

Um Events auslösen zu können, abhängig vom Raum, muss der aktuelle Raum, in welchem sich der Spieler befindet, nachverfolgt werden, dies wurde nun auch mit der neuen Dungeongenerierung umgesetzt anhand der Distanz zu den zufällig generierten Voronoipunkten. 

Ebenfalls wurde aufgrund der neuen Dungeongenerierung der Türschließmechanismus auf entsprechende Raumtypen angewandt und aktualisiert.

Da die Möglichkeit Gegenstände auszurüsten und somit Ausrüstung möglich gemacht wurde, lag es nahe die Inventar Benutzeroberfläche zu überarbeiten, um dort auch die Ausrüstung darstellen zu können.

Es wurde die Spitzhacke zum einreißen von Mauern hinzugefügt und über den Weg mithilfe eines minimalen Spannbaums im nächstgelegenen Itemraum instanziiert.
***
# Sprint 13
**_(06.06.2025 - 15.06.2025)_**
## Ziele:
* Gegner sind besiegbar
* Weitere Gegnertypen hinzufügen
* Wände zerstörbar machen
* Bossraum Türen bleiben geschlossen
* ItemInstance als abstract ScriptableObject 

## Ergebnisse:
Da bisher nur Platzhalter in der Schadenslogik verwendet wurden, mussten die neuen Gegner ebenfalls mit der Logik des Schadenerleidens und -zufügens verbunden werden. 

Für mehr Variation bei den Gegnern wurde ein Typ hinzugefügt, welcher hinzugefügt, die schwächere Duplikate von sich erzeugen können (Spawner). Ein weiterer neuer Gegnertyp kann sich schnell mit kleineren Teleports in Richtung des Spielers bewegen. Zuletzt wurde eine Variante hinzugefügt, welche sich nur dem Spieler nähert, wenn er diesen auch sieht.

Um den Dungeon individuell erkunden zu können, wurden zerstörbare Wände hinzugefügt, welche mit einer Spitzhacke eingerissen werden können. 

Die Funktionalität, dass solange kein Schlüssel zur Tür eines Bossraums ausgegeben wird, die Türen zu diesem Raum geschlossen bleiben, wurde eingebaut. 

In unseren Skripten hat sich ergeben, aufgrund der Möglichkeiten hinsichtlich Funktionalitäten und Verwendung, dass wir aus der Klasse ItemInstance ein ScriptableObject machen, um diese leichter instanziieren und variieren zu können.
***
# Sprint 14
**_(16.06.2025 - 21.06.2025)_**
## Ziele:
* Instanziierung von Gegenständen in neuer Dungeongenerierung
* Icons für Ausrüstungsplätze

## Ergebnisse:
Durch die neue Generierung des Dungeons und dessen Räume, musste die Gegenstandsplatzierung und -instanziierung neu implementiert werden. Man hat in den Räumen die kürzeste Distanz zu den Nachbarn ausgewählt, diese halbiert und mit einem Sicherheitsfaktoren versehen, um zu gewährleisten, dass man sicher im Raum bleibt, wenn man etwas positionieren möchte. 

Um zu erkennen, welche Art von Ausrüstung auf welchen Platz gehört, wurden selbst erstellte Platzhalterbilder in das Ausrüstungsinventar eingebaut.
***
# Sprint 15
**_(22.06.2025 - 28.06.2025)_**
## Ziele:
* Erweiterung der Erscheinungslogik um Gegner- und Minispielinstanziierung
* Finalisierung des Inventarsystems

## Ergebnisse:
Die Instanziierungslogik für Objekte wurde nun erweitert, um Gegner und Minispiele zufällig erscheinen zu lassen. Hierfür wurden die Klassen EnemySpawnerVoronoi und MiniGameSpawnerVoronoi erstellt.

Das Inventarsystem wurde soweit fertiggestellt, dass es verwendbar ist mit den neuen Klassen Item und es auch mit Ausrüstung funktioniert. Ausrüstung hat die Klasse Equipment bekommen, um die Zuordnung im Inventar zu erleichtern von Programmiererseite.
***
# Sprint 16
**_(29.06.2025 - 06.07.2025)_**
## Ziele:
* Bossraumschlüssel hinzufügen
* kleinere Codesäuberungen
* Refactoring von InventoryManager

## Ergebnisse:
Der Bossraumschlüssel wurde ganzheitlich hinzugefügt, das bedeutet, dass sowohl 3D-Modell, ein Bild für das Inventar und das entsprechende Skript implementiert wurden.

Es haben auch kleinere Codesäuberungen stattgefunden, so wurde aus der Klasse Inventory_V3 die Klasse Inventory im gesamten Projekt oder auch an diversen Stellen Kommentare hinzugefügt. 

Im gleichen Zuge wurde das Skript des InventoryManager verbessert, sodass er jetzt bei seinen Membervariablen Kommentare hat, wofür diese sind, die Funktionen wurden ebenfalls kommentiert und diverse kleinere Funktionen hinzugefügt, um die Les- und Wartbarkeit zu erhöhen.
*** 
# Sprint 17
**_(07.07.2025 - 13.07.2025)_**
## Ziele:
* Lebenspunktestand visuell untermalen mit Vignette
* Lebenspunktebalken einbauen
* Dungeonkarte einbauen
* Bossraumtür erkennbar machen
* Spitzhacke visuelle und codeseitige Grundlage
* Anpassen der Säulentrefferbox

## Ergebnisse:
Der Lebenspunktestand des Spielers wurde visuell untermalt mit Hilfe einer Vignette, die auf das Bild gelegt wird und je nach Lebenspunktestand etwas mehr Bedrohlichkeit der Situation darstellt. 

Ein Lebenspunktebalken wurde in der generellen Benutzeroberfläche hinzugefügt, damit der Spieler sehen kann, wie viele Lebenspunkte er im Verhältnis zum maximalen Leben hat. 

Es wurde eine Karte zur Orientierung im Dungeon eingebaut, die man durch Drücken der M-Taste öffnen kann und immer in die Blickrichtung des Spielers mittels eines Pfeils darstellt.

Die Bossraumtüren wurden mit einem Shader versehen, sodass erkennbar ist, dass sich diese Türen von den anderen aus dem Dungeon unterscheiden und diese nicht einfach geöffnet werden können.

Einer der Schlüsselgegenstände, die Spitzhacke, haben mit einem 3D-Modell, Bild für das Inventar und Anlegen als ScriptableObject Einzug ins Projekt gefunden. 

Beim Testen des Spiels ist aufgefallen, dass manchmal der Durchgang durch eine Tür verhindert wird. Das lag daran, dass die Türen sehr nah an Säulen waren, welche eine größere Kollisionsbox hatten, als notwendig und somit den Spieler daran hinderten, die Tür durchqueren zu können. 
***
# Sprint 18
**_(14.07.2025 - 20.07.2025)_**
## Ziele:
* Spitzhacken Interaktion mit zerstörbaren Wänden
* Statuswerte einbauen

## Ergebnisse:
Nachdem die Spitzhacke im vorherigen Sprint ins Projekt gekommen ist, wurde in diesem Sprint die Interaktion mit den zerstörbaren Wänden eingebaut, sodass man sich nun durch den Dungeon auch durch diese Wände bewegen kann.

Es wurde auch eine Klasse implementiert, die Statuswerte speichert und diese aktualisiert.
***
# Sprint 19
**_(21.07.2025 - 25.07.2025)_**
## Ziele:
* Gegenstand kenntlich machen mit Hilfe eines Shaders um 3D-Objekt in der Szene
* Statuswerte global verwendbar machen
* Entfernen alter Lebenspunkteklassen

## Ergebnisse:
Nachdem Gegenstände manchmal nicht erkennbar waren aufgrund ihrer 3D-Modelle, wurden diese um einen Shader erweitert.

Das Statuswert Objekt wurde vom Spieler auch auf Gegner ausgeweitet, um die Werte besser steuern und ansprechen zu können.

Aus vorherigen Aufgaben waren noch Dateien und Klassen vorhanden, die nicht mehr unseren Programmcode-Ansprüchen genügten und mangelhaft funktional waren, wurden diese aufgrund des neu eingeführten Statuswertobjekts hinausgeworfen. 
***
# Sprint 20
**_(26.07.2025 - 03.08.2025)_**
## Ziele:
* In VoronoiGenerator den globalen Initiierungswert für Zufallswerte verwenden
* Seltenheitsfarbe des Gegenstandes bei Shader in 3D-Szene verwenden
* neue Vorlage für Projektile
* Einbauen von unterschiedlichen Skyboxen
* Anpassung des globalen Lichts an Shader des Bodens
* Grundlegende Struktur der Speicherliste

## Ergebnisse:
In der Klasse VoronoiGenerator wurden die sehr früh angelegten Shader verwendet zur Veränderung der Darstellung des Bodens und um auch die Erscheinung dieser deterministisch zu machen, musste der Initiierungswert auch hier Einzug finden.

Da die Gegenstände unterschiedliche Seltenheiten haben und das im Vorfeld nicht erkennbar war, welche Gegenstände selten sind und welche nicht, wurde die Shaderfarbe an die Farbe der Seltenheit für das Inventar angepasst. 

Dadurch, dass die Gegner, als auch der Spieler das gleiche Projektilobjekt verwenden, wurde eine neue Vorlage für die Projektile der Gegner erstellt, um diese besser unterscheiden zu können. 

Um die Stimmigkeit der visuellen Darstellung ein wenig anzugleichen, wurden neue Skyboxen durch das Paket von Boxophobic hinzugefügt und farblich abgestimmt. 

Das globale Licht innerhalb des Dungeons wurde auch durch das Skript angesteuert und entsprechend farblich an die Shader des Dungeons angepasst, um ein visuell ansprechendes Erlebnis zu schaffen.

Das Thema Speicherstand stand schon länger auf der Liste der Themen, die wir besprechen und angehen mussten und haben es angegangen und uns darauf geeinigt, welche Sachen definitiv gespeichert werden müssen, welche vernachlässigbar sind. Somit haben wir uns auf eine grundlegende Struktur geeinigt, die Umsetzung erfolgt im nächsten Sprint.
***
# Sprint 21
**_(04.08.2025 - 17.08.2025)_**
Ziel dieses Sprints war es, sich ausschließlich auf das Speichersystem zu fokussieren. Dadurch, dass an vielen Stellen Zufallswerte verwendet wurden und das ein ziemlich komplexes Thema ist, wollten wir das als Gruppe in gemeinsamen Meetings angehen. 

In den nachfolgenden Sprints ging es darum, weitere Fehlverhalten zu beheben, da die Kernfunktionalitäten, bis auf wenige Ausnahmen, bereits vorhanden sind.
***
# Sprint 22
**_(18.08.2025 - 24.08.2025)_**
Ziel dieses Sprints ist es möglichst viele unerwünschte Verhaltensweisen und Bugs zu finden und diese zu beheben, die uns während des Spielens aufgefallen sind. Ebenfalls wollen wir die letzten fehlenden Aufgaben abschließen. 

Ergebnisse:
Da die Türen in manchen Situationen bis zu einem gewissen Grad skaliert werden in ihrer Breite, hatte dies zur Folge, dass der Spieler diese nicht durchqueren konnte. Zur Lösung dieses Problems haben wir uns dazu entschieden, die Kollisionsbox des Spielers zu verkleinern und mehr an die Größe der Figur anzupassen. 

Es gibt Gegenstände, die instanziiert werden müssen und diese sollten exakt einmal vorhanden sein auf der Ebene, alle Itemräume übergreifend. Diese Funktion haben wir eingeführt, indem wir bei der Verteilung für die Distributor eine weitere Liste eingefügt haben, die Pflichtgegenstände darstellt und diese zuerst zurückgibt, bevor ein zufälliges Element ausgewählt wird. 

Um das Leben des Spielers wieder auffüllen zu können, haben wir einen Lebenspunktetrank in das Spiel eingefügt und zu den Elementen hinzugefügt, die im Dungeon erscheinen können.
***
# Sprint 23
**_(25.08.2025 - 03.09.2025)_**
## Ziel:
* Da wir mit den offenen Punkten unserer Liste im letzten Sprint nicht fertig geworden sind, haben wir in diesem Sprint mit der Abarbeitung dieser weitergemacht. Entsprechend gestaltet sich unser Ziel, in diesem Sprint diese vollständig abzuarbeiten.

## Ergebnisse:
Bis zu diesem Sprint war noch kein Verhalten implementiert, sollte die Lebenspunkte des Spieler auf 0 sinken. Wir haben somit ein Fenster eingebaut, welches anzeigt, dass das Spiel vorbei ist, da man gestorben ist. Im Anschluss hat man die Möglichkeit, seinen letzten Speicherpunkt erneut zu laden, ein neues Spiel zu starten oder das Spiel zu verlassen.

Da die Türen verschlossen werden, sollte man in einen Fragenminispielraum kommen, öffnen sich diese nun nach erfolgreichem Absolvieren der Fragen.

Der Bossraumschlüssel wird nun ausgehändigt, nachdem das Minispiel zum Nachzeichnen der Glyphen erfolgreich abgeschlossen wurde. 

Die Größe und Startposition zum Boden wurde an den Gegner angepasst, um ein stimmigeres Erlebnis zu schaffen. Im Zuge dessen wurde auch das Statuswertobjekt bei den Gegner angebunden, sodass alle Werte, wie Geschwindigkeit, Leben und Schaden einheitlich gesteuert werden können. Die Statuswerte wurden im Anschluss auch angepasst, sodass das Spielerlebnis besser wurde.

Die Türen in einem Gegnerraum schließen sich nach Betreten und öffnen sich nun erst, wenn alle Gegner besiegt sind. 

Im Rahmen des Testens ist uns aufgefallen, dass der Effekt der Spitzhacke eine Mauer zerschlagen nicht an den Ablauf der Animation gekoppelt war, dies haben wir ebenfalls behoben und die Mauer kann nicht weniger als 0 Lebenspunkte haben (@Todo: check wie viel Leben die Mauer hat).

Um im Bossraum etwas anspruchsvollere Gegner anzutreffen, wurde eine Liste von Gegnern für den Bossraum erstellt und ebenfalls Hindernisse hinzugefügt, um einen bisher noch gar nicht genutzten Gegnertypen vollumfänglich einsetzen zu können. 

Es wurden 3D Modelle aus einem externen Paket importiert, um ein paar Gegenstände visuell ansprechender zu gestalten.

Die Vignette für die Untermalung der Lebenspunkte hatte zuvor nur bei der Reduzierung von Lebenspunkten einen linear interpolierten Übergang gemacht, dies ist nun auch bei der Erhöhung von Lebenspunkten der Fall. 

Zur Bestimmung der zu zeichnenden Glyphe wurde ein sammelbarer Gegenstand in das Spiel eingebunden, der die vorgesehene Glyphe dem Spieler zeigt.

Nachdem das Statuswertobjekt sowohl beim Spieler, als auch bei Gegnern eingeführt wurde, ist uns aufgefallen, dass es einige Unregelmäßigkeiten in der Lebenspunkteberechnung gab, wenn ein Gegner mit dem Spieler kollidiert. Daraufhin haben wir die Interaktionsskripte PlayerInteraction und EnemyInteraction korrigieren müssen, damit die Werte korrekt aktualisiert werden. 
***
# Sprint 24
**_(04.09.2025 - 10.09.2025)_**
## Ziele:
* Hinzufügen von Vegetation in Dungeon
* Levelfortschritt hinzufügen
* Korrektur der Spielerfigur
* Hinzufügen verschiedener Heilungstränke
* Koppelung von tatsächlicher und hinterlegter Spielergeschwindigkeit
* Skalierung von Werten anhand des Levels
* Hinzufügen von Levelfortschrittanzeige
* Ausschluss von Überlagerung mehrer Benutzeroberflächen
* Korrektur von kürzester Weg zu Gegenstandsraum
* Abspeichern des Fortschritts von Minispielen

## Ergebnisse:
Da der Dungeon an einigen Stellen etwas leer ausgesehen hat, haben wir uns dazu entschieden, die Darstellung etwas zu verbessern, indem Pflanzen im Dungeon hinzugefügt werden.

Um ein Gefühl von Belohnung beim Spieler zu erzeugen, haben wir in diesem Sprint den Levelfortschritt hinzugefügt und ebenfalls eine Anzeige in den Pause- und Spielendebildschirm dafür eingebaut, damit ersichtlich ist, in welchem Level man sich befindet beziehungsweise wie weit man gekommen ist. Gleichzeitig haben wir auch eine Skalierung von Werten bei Gegnern und Bossen hinzugefügt, damit sich das Fortschreiten auch umfassender anfühlt. 

Da die Spielerfigur immer noch etwas unpassend war hinsichtlich der Breite, wurde dies korrigiert. 

Einzug haben verschiedene Lebenspunktetränke in das Spiel gefunden, welche 25%, 50%, 75% oder 100% der maximalen Lebenspunkte heilen. 

Bisher waren die Bewegungsgeschwindigkeit des Spielers und die eingetragene Geschwindigkeit des Spielers aus seinem zugehörigen Statuswertobjekt nicht verbunden, was bei der Ausrüstung von Gegenständen, welche die Geschwindigkeit beeinflussen, dafür sorgte, dass sich nichts verändert hatte, dieses Unstimmigkeit wurde behoben.

Bei der Skalierung von Werten anhand des Levels wurden nicht nur die Gegner und Bosse berücksichtigt, sondern auch die Größe des Dungeons und dessen Raumzahl, welche sich nun mit dem Fortschreiten des Levels erhöht.

Sobald eine Benutzeroberfläche aktiviert wurde, sei es die vom Inventar oder vom Pausemenü, so konnten die jeweils nicht aktiven Benutzeroberflächen noch aktiviert werden und überlagerten die zuvor aktivierten. Dies ist gelöst worden, indem mehr Abfragen in den UIManager eingebaut wurden beim Drücken der jeweiligen Tasten zum zugehörigen Bildschirm.

Der kürzeste Weg zum nächstgelegenen Itemraum, um dort die Spitzhacke erscheinen zu lassen, führte manchmal über einen Bossraum, was uns dazu zwang die Methode FindShortestPathWithoutBossRoom einzubauen, damit die Spitzhacke immer erreichbar ist. 

Da die Minispiele bei speichern innerhalb eines Levels neu gespielt werden mussten, haben wir sie daraufhin in unsere Liste der zu speichernden Zustände aufgenommen, damit der Spieler nicht beim Laden eines Spielstandes dazu gezwungen wird Minispiele erneut absolvieren zu müssen. 
***
# Sprint 25 (finaler Sprint)
**_(11.09.2025 - 25.09.2025)_**
## Ziele:
* Zusammenführung der Dokumentation des Codes 
* Entfernen von nicht mehr notwendigen Paketen und Codeteilen

## Ergebnisse:
Der Programmcode wurde im vorherigen Sprint mit Kommentaren versehen. In diesem Sprint war die Zusammenführung davon notwendig, da es in manchen Dateien Veränderungen von zwei oder mehr Personen gab und dies mit Vorsicht zu lösen gilt.

Im Anschluss an die Zusammenführung wurden Codeteile und eingebaute Pakete entfernt, die nicht mehr Verwendung im Projekt gefunden haben. Dies erleichtert die Übersicht im Projekt zu bewahren. 


