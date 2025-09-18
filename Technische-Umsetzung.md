## Game Engine & Tools
Wir haben das Projekt mit der Game Engine Unity 6 und in C# umgesetzt. Für die Kameraführung kommt Cinemachine zum Einsatz, damit sich Perspektivwechsel und Zielverfolgung ohne eigenen Kameracode sauber steuern lassen. Die Gegner und Minispiele nutzen trainierte ML-Agents Modelle, die als ONNX in Unity geladen und zur Laufzeit ausgeführt werden. Die Inhalte stammen aus eigenen Assets und kuratierten Asset-Paketen, die wir nach Kategorien wie Dungeon, Gegner und Items organisiert haben.

## Shader & Materialeffekte
In Unity lassen sich Shader entweder mit dem visuellen Shader Graph erstellen oder direkt in HLSL programmieren. Wir nutzen beide Wege. Shader Graph setzen wir dort ein, wo schnelle Iteration und Parametrisierung wichtig sind. Eigene HLSL-Shader verwenden wir für Effekte mit genauer Kontrolle über Vertex Bewegung und Blending.

Für den Boden existieren zwei Varianten. Die erste Variante bleibt geometrisch ruhig und entsteht im Shader Graph mit dem Voronoi-Node. Aus derselben Graph-Struktur haben wir mehrere Farbschemata abgeleitet, zum Beispiel eine rötliche „Lava“-Fläche, eine „Wasser“-Fläche, eine grünliche Fläche sowie zusätzlich eine neutrale Steinvariante. Technisch ist es eine gemeinsame Shader-Variante mit unterschiedlichen Materialfarben, sodass vier Bodenlooks ohne zusätzliche Meshes verfügbar sind. Die zweite Variante nutzt Vertex Displacement in HLSL. Zwei zeitabhängige Kosinuswellen verschieben die y-Position der Vertices und formen eine weiche Wellenstruktur. Die Fragmentstufe mischt zwei Grundfarben abhängig von der Wellenhöhe und kann optional ein feines UV-Gitter überlagern. Amplitude, Geschwindigkeit, Tiling und Farbwerte sind Materialparameter.

Das Ausgangsobjekt für den Wechsel in die nächste Ebene verwendet einen Shader-Graph mit Emissionsmaske. Eine getaktete Zeitfunktion verschiebt die Maske über die UVs und mischt zwei Farben in den Emissionskanal. So entstehen klare Leuchtstreifen, die den Ausgang deutlich markieren, ohne zusätzliche Geometrie.

Die brüchige Wand erhält einen Twirl-Graph. Dieser dreht die UVs um ein Zentrum und moduliert die Drehstärke mit Simple Noise. Stärke, Geschwindigkeit und Rauschanteil sind einstellbar. Das Material wirkt damit leicht verdreht und macht die Instabilität der Wand sichtbar.

Items bekommen einen Aura-Shader. Er rendert additiv ohne Tiefenschreiben, kombiniert einen vertikalen Farbverlauf mit einer zeitabhängigen Welle in den UVs und erzeugt so ein weiches, pulsierendes Leuchten, das Beute zuverlässig hervorhebt.

An den Boss Türen liegt eine Nebelwand. Dafür nutzen wir einen Nebel-Shader mit zwei unterschiedlich skalierten und verschobenen Rausch Layern, die vertikal scrollen. Eine doppelte Pulsfunktion steuert die Emission zwischen einem minimalen und einem maximalen Wert. Der Pass rendert transparent mit Alpha-Blending und ohne Z-Write, dadurch legt sich der Nebel sauber vor die Tür und bleibt halb durchsichtig.

Mehrere Materialeigenschaften werden zur Laufzeit per Skript gesetzt. Der Seed wählt zum Beispiel eine der vier Boden Farbvarianten aus und kann Intensität, Tiling oder Geschwindigkeit der Effekte deterministisch vorgeben. So bleibt ein Durchlauf reproduzierbar und wirkt dennoch abwechslungsreich. Das beigefügte Bild zeigt die Übersichtsszene mit allen verwendeten Shadern.

![image_alt](https://github.com/haithameleuch/Projektarbeit_24_25/blob/main/Projektarbeit/Images/Shader.png?raw=true)

## Architektur (Klassenstruktur, Interfaces)
Das Projekt folgt der komponentenbasierten Architektur von Unity und ist nach Aufgabenbereichen in Ordnern gegliedert. Typische Bereiche sind Dungeon für Generierung und Datenmodell, Manager für Laufzeitsteuerung und Zustände, Controller für Eingabe und Spieleraktionen, Kamera für Kamera Logik, Spawning für das Platzieren von Inhalten, Interaction für Weltinteraktionen, Inventory und Items für Ausrüstung und Beute, Enemy für Gegner, MiniGame für die Zeichenrätsel, Saving für Persistenz, Shooting für Projektilsysteme sowie UI. Jede Komponente besitzt eine klar abgegrenzte Verantwortung und kommuniziert über Datenträger, Interfaces und Ereignisse, statt direkte Abhängigkeiten aufzubauen.

Die Klassenstruktur trennt Daten von Verhalten. Der VoronoiGenerator erzeugt die Geometrie und baut daraus den DungeonGraph mit Räumen, Kantenkennungen und Nachbarschaften. Room, Point, Edge und Triangle sind reine Datenklassen, die keine Spielregeln enthalten. Der GameManagerVoronoi orchestriert den Ablauf, liest den Seed, startet die Generierung, setzt den Spieler, verfolgt den aktuellen Raum und stößt je nach Raumtyp die passenden Systeme an. Manager wie EventManager, UIManager, CameraManager und ObjectPoolManager kapseln Querschnittsfunktionen. Controller wie FirstPersonPlayerController, PlayerShooting und PlayerPickaxeController setzen Eingaben in Bewegung, Schüsse und Werkzeuge um. Weltobjekte wie Türen und brüchige Wände sind Prefabs mit schlanken Komponenten wie OpenDoor und DestroyableWallInteraction, die ihren Zustand aus dem Save laden und Änderungen wieder zurückschreiben.

Interfaces sorgen dafür, dass Systeme austauschbar bleiben. IInteractable definiert ein einheitliches Verhalten für Objekte, mit denen der Spieler in der Nähe interagieren kann. Das wird bei brüchigen Wänden, Minispieltafeln und ähnlichen Interaktionen verwendet und erlaubt Wiederholaufrufe, solange der Spieler im Wirkbereich steht. ISpawnerVoronoi beschreibt das Platzieren von Inhalten in Räumen. Items, Gegner, Minigames und der Boss nutzen jeweils eigene Spawner, die alle dasselbe Interface erfüllen und damit ohne Änderungen am Manager ergänzt oder ausgetauscht werden können. Für die Verteilung von Items kommt ein generischer Distributor zum Einsatz, der Mussgegenstände bevorzugt ausliefert und sonst nach Seltenheit auswählt. Lose Kopplung entsteht über den EventManager, der Öffnen und Schließen von Türen, die Bossvarianten und die Aktivierung der Zeichenansicht als C-Sharp-Events bereitstellt. Komponenten abonnieren die Ereignisse und reagieren, ohne gegenseitig direkte Referenzen zu halten.

Die Abhängigkeitsrichtung bleibt dabei bewusst einfach. Daten fließen vom DungeonGraph zu Spawnern, Controllern und UI, Entscheidungen werden im GameManager oder im jeweiligen System getroffen, Rückmeldungen laufen über Events und den Save. Dadurch bleibt die Struktur übersichtlich, Erweiterungen wie neue Gegnertypen, Minispiele oder zusätzliche Raumrollen lassen sich hinzufügen, ohne bestehende Klassen umzuschreiben.

## ScriptableObjects & Events
Die Scriptable Objects in Unity sind Objekte von Klassen, die schon vor Programmstart erstellt werden können. Außerdem sind diese Objekte und auch Änderungen an ihnen persistent. Dadurch eignen sie sich gut dazu, Daten zu speichern, sind aber weniger sinnvoll für alle Anwendungen, in denen sich die Werte häufiger ändern. Für die Items haben wir Scriptable Objects für die Daten eines Items genommen, also den Namen etc., damit wir, um ein neues Item in die Spielwelt zu setzen, nicht komplett neue Objekte erzeugen müssen, sondern nur eine neue Referenz auf das Scriptable Objekt. Ein weiterer Vorteil daran ist, dass eine Item Änderung nur in diesem Scriptable Objekt gemacht werden muss und für alle Items dieses Typs gilt.

Der EventManager stellt C#-Events für Türen und die Zeichenansicht bereit. Komponenten wie OpenDoor abonnieren diese Ereignisse und schalten Kollision und Sichtbarkeit ohne direkte Kopplung an andere Skripte. Manager, Gegner und Interaktionen lösen die passenden Ereignisse aus, wodurch Öffnen, Schließen und Boss-Sperren zuverlässig und übersichtlich gesteuert werden.

## KI & ML-Agents

### Gegner-KI


Für die Entwicklung der Gegner-KI haben wir hauptsächlich **Unity ML-Agents** in Kombination mit **Reinforcement Learning (RL)** eingesetzt. Unity ML-Agents stellt eine Schnittstelle zwischen der Unity-Spielwelt und externen Python-basierten Trainingsskripten bereit und ermöglicht es, KI-Agenten in einer simulierten Umgebung zu trainieren.

#### Frameworks und Libraries

- **Unity ML-Agents Toolkit:**  
  - Zentrale Plattform zum Trainieren der Gegner.  
  - Unterstützt kontinuierliche und diskrete Aktionen → flüssige Bewegungen und physikbasierte Drehungen.  
  - Belohnungssysteme (Rewards) steuern das Verhalten der Agenten.  
  - Nach dem Training werden die Modelle im **ONNX-Format** exportiert und in Unity für die Echtzeit-Inferenz verwendet.

- **Python:**  
  - Steuert den Trainingsprozess außerhalb von Unity.  
  - Ermöglicht Reinforcement-Learning-Algorithmen wie **Proximal Policy Optimization (PPO)**.

- **NumPy und PyTorch:**  
  - Für Datenvorverarbeitung und Netzwerkberechnungen, insbesondere für komplexere Gegner wie **Ghost** oder **Finder**.

#### Wie wenden wir die Libraries an?

- **Nahkampfgegner** wie Bigstalker verfolgen den Spieler flüssig.  
- **Fernkampfgegner** wie Shooter und Drone nutzen gezielte Projektilangriffe.  
- **Boss-Gegner** wie Spawnling oder Finder kombinieren trainierte Modelle für komplexe Fähigkeiten wie **Spawning** oder **adaptive Pfadfindung**.

#### Wie haben wir die Gegner trainiert?

![image_alt](https://github.com/haithameleuch/Projektarbeit_24_25/blob/main/Projektarbeit/Images/ReinforcementLearningPrefabs.png?raw=true)

Im Grunde haben wir drei verschiedene Fähigkeiten, die je nach Art und Ziel der Fähigkeit mit verschiedenen Parametern konfiguriert werden können.  Die Fähigkeiten lauten:
* **Pfadfindung:** Der Gegner kann den Spieler ohne Hindernisse finden.  
* **Hindernisumgehung:** Der Gegner umgeht mehrere Hindernisse, um den Spieler zu erreichen.  
* ** Shooter:** Der Gegner versucht, den Spieler zu erschießen.  
Beim Training versucht der Gegner immer, den Spieler zu finden und zu erschießen. 
Für das Training versucht der Gegner immer, den Spieler zu finden und zu erschießen. Zu Beginn jeder Episode startet der Spieler an einem zufälligen Ort, und der Gegner handelt entsprechend seiner Aufgabe.
Um das Training effizienter zu gestalten, haben wir ein Prefab erstellt, das sowohl einen Gegner als auch einen Spieler enthält. Durch die Instanziierung mehrerer Prefabs kann ein einzelner Agent gleichzeitig mit vielen verschiedenen Szenarien interagieren. Dadurch kann der Agent die Auswirkungen seiner aktuellen Strategie über mehrere Instanzen hinweg beobachten, was zu effektiverem Feedback, schnellerem Lernen und letztendlich zu einem schnelleren Training führt.
In der Abbildung oben (als Beispiel zeigen wir Pfadfindung Skill und Bigstalket Gegner) zeigt die linke Seite ein einzelnes Prefab, während die rechte Seite mehrere Prefabs mit Spielern an verschiedenen Orten zeigt. Dank ML-Agents senden alle Prefabs Beobachtungen und Feedback an einen einzigen Agenten, sodass dieser aus mehreren Umgebungen gleichzeitig lernen kann.

Im obigen Bild (das als Beispiele die Fähigkeit Pfadfindung und Bigstalket-Gegner zeigt) ist auf der linken Seite ein einzelnes Prefab zu sehen, während auf der rechten Seite mehrere Prefabs mit Spielern an verschiedenen Orten zu sehen sind. Dank ML-Agents senden alle Prefabs Beobachtungen und Feedback an einen einzigen Agenten, sodass dieser gleichzeitig aus mehreren Umgebungen lernen kann.

#### Ergebnisse
Als Beispiel zeigen wir hier das Training des Hunter-Enemy-Agenten: Im Folgenden sieht man Cumulative Reward und Policy Loss – die den Verlauf des Reinforcement-Learning-Trainings darstellen. Anfangs schwanken die kumulierten Belohnungen stark (Explorationsphase), ab etwa 100.000 Schritten stieg die Performance und stabilisierte sich nach 200.000 Schritten auf einem Plateau mit Werten zwischen 12 und 14. Der Policy Loss sank dabei von ca. 0,0188 auf 0,0168, was den Übergang in eine konvergente Phase verdeutlicht. Der Verlauf des Policy Loss bestätigt diesen Trend. 

![image_alt](https://github.com/haithameleuch/Projektarbeit_24_25/blob/main/Projektarbeit/Images/TrainigReward.png?raw=true)
![image_alt](https://github.com/haithameleuch/Projektarbeit_24_25/blob/main/Projektarbeit/Images/TrainingPolicy.png?raw=true)


Zusammenfassend zeigt das Training, dass der Hunter-Enemy-Agent erfolgreich gelernt hat, eine effektive Strategie zu entwickeln, die eine stabile, aber begrenzte Performance ermöglicht.

---

### MiniGames

Für die MiniGames haben wir neuronale Netzwerke zur Klassifizierung von Spielerinteraktionen eingesetzt. Die Spiele **Digit Drawer** und **Glyph Drawer** ermöglichen es den Spielern, Zahlen oder Glyphen auf einem Canvas zu zeichnen, die anschließend von der KI erkannt werden.

#### Frameworks und Libraries

- **Unity Sentis / Tensor:**  
  - Echtzeit-Verarbeitung der gezeichneten Bilder innerhalb von Unity.  
  - Liefert Wahrscheinlichkeiten für alle möglichen Ziffern oder Glyphen.

- **Python & PyTorch:**  
  - Training der Modelle außerhalb von Unity.  
  - **Convolutional Neural Networks (CNN)** zur Klassifizierung von Ziffern und Glyphen.

- **ONNX-Format:**  
  - Modelle werden exportiert und in Unity für Echtzeit-Inferenz verwendet.

- **Matplotlib / Confusion Matrix:**  
  - Analyse der Klassifikationsleistung (Accuracy, Fehlklassifikationen).

- **Vortrainiertes MNIST-Modell:**  
  - Für die Ziffernerkennung im Digit Drawer zur effizienten Klassifizierung.

---

### Digit Drawer – Implementierungsdetails

1. **Fragen-Management (QuestionManager):**  
   - Alle Fragen und Antworten als Question-Objekte gespeichert.  
   - Beim Spielstart wird eine zufällige Frage angezeigt.

2. **Zeichnen auf dem Canvas (CanvasDraw):**  
   - Spieler zeichnet die Antwort auf dem Canvas.

3. **KI-Klassifizierung (Classifier):**  
   - Bild wird auf 28×28 Pixel skaliert und ggf. invertiert.  
   - Neuronales Netzwerk (Unity Sentis / Tensor) verarbeitet das Bild.  
   - Liefert Wahrscheinlichkeiten für alle Ziffern; die höchste Wahrscheinlichkeit wird als Vorhersage verwendet.

4. **Überprüfung und Belohnung:**  
   - Vorhergesagte Ziffer wird mit der richtigen Antwort verglichen (CheckAnswer).  
   - Korrekt → Zähler erhöht, Fortschritt im UI angezeigt („3/10 richtig“).  
   - Nach einer bestimmten Anzahl korrekter Antworten → **"The One Ring"** wird gespawnt.  
   - Falsch → keine Belohnung, Frage kann erneut versucht werden.

5. **UI und Spielerfeedback:**  
   - Meldungen: „Done!“ oder „You have The One Ring!“  
   - Fragenboard zeigt „No Questions!“.

---

### Glyph Drawer – Implementierungsdetails

1. **Glyph-Management (CanvasDraw / RefGlyph):**  
Alle erwarteten Glyphen werden als Liste von Indizes gespeichert, wobei jede Glyphe in einem Dictionary mit einem Namen verknüpft ist (z. B. 0 → „air“). Das Spiel zeigt dem Spieler den Namen der Glyphe an, die er zeichnen soll. Nach erfolgreichem Zeichnen wird die Glyphe aus 

2. **KI-Klassifizierung (Classifier):**  
* Die vom Spieler gezeichnete Glyphe wird auf 28×28 Pixel skaliert, in Graustufen konvertiert und normalisiert. Anschließend verarbeitet die KI das Bild über ein neuronales Netzwerk (Unity Sentis / Tensor), das Wahrscheinlichkeiten für alle möglichen Glyphen ausgibt. Die Glyphe mit der höchsten Wahrscheinlichkeit wird als Vorhersage verwendet.
* Für das Glyphen-Minispiel wurde ein eigenes Dataset mit acht Klassen erstellt: „air“, „earth“, „energy“, „fire“, „light“, „power“, „time“ und „water“ für jede Klasse minimal 250 maximal 500 Beispiele. Die Bilder wurden in Trainings-, Test- und Evaluationssets aufgeteilt (80 %, 10 %, 10 %). Das Convolutional Neural Network (CNN) zur automatischen Klassifizierung besteht aus mehreren Faltungs- und Pooling-Schichten, gefolgt von voll verbundenen Schichten (siehe Architektur in Abb.). Als Loss-Funktion wurde Cross-Entropy Loss verwendet, und der Optimizer war Adam mit einer Lernrate von 0,001.

![image_alt](https://github.com/haithameleuch/Projektarbeit_24_25/blob/main/Projektarbeit/Images/NetworkArchitecture.png?raw=true)

* Nach Abschluss des Trainings wurde das Modell als ONNX-Datei exportiert und in Unity eingebunden.
* Im Folgenden stellen wir Konfusionsmatrix und Trainingsgenauigkeit pro Epoche bereit. Die Konfusionsmatrix zeigt, dass das Modell die meisten Klassen korrekt vorhersagt und nur wenige Fehlklassifikationen aufweist. Das Diagramm zur Trainingsgenauigkeit pro Epoche zeigt, dass diese schnell ansteigt und sich nach einigen Epochen bei fast 100 % stabilisiert. Zusammen zeigen sie, dass CNN effektiv gelernt hat, die acht Glyphenklassen mit hoher Genauigkeit zu klassifizieren.


![image_alt](https://github.com/haithameleuch/Projektarbeit_24_25/blob/main/Projektarbeit/Images/GlyphTraining.png?raw=true)


3. **UI und Spielerfeedback:**  
Die aktuelle Glyphe, die der Spieler zeichnen soll, wird deutlich im UI angezeigt, zum Beispiel „fire“. Während der Spieler die Glyphe auf dem Canvas zeichnet, verarbeitet die KI das Bild in Echtzeit und zeigt Wahrscheinlichkeiten für mögliche Vorhersagen an, sodass der Spieler direkt sehen kann, wie gut seine Zeichnung erkannt wird. Gleichzeitig wird der Fortschritt der Spieleraufgaben angezeigt, sodass er nachvollziehen kann, welche Glyphen bereits korrekt gezeichnet wurden. Sobald alle Glyphen richtig gezeichnet sind, wird ein spezielles Objekt, der Boss-Ram-Schlüssel, in der Nähe des Canvas in der Spielwelt gespawnt. Die UI informiert den Spieler über diesen Erfolg mit einer Nachricht wie „You have the boss key!“. Wenn keine Glyphen mehr zur Verfügung stehen, wird die Meldung „No Glyphs!“ angezeigt, um dem Spieler klarzumachen, dass alle Aufgaben abgeschlossen sind.


## Versionierung & Zusammenarbeit
Wir arbeiten mit einem GitHub Repository. Aufgaben werden in einem Kanban Board gepflegt mit Spalten für Backlog, in Arbeit, Review und erledigt. Änderungen entstehen auf kurzen Feature Branches und werden per Pull Request in den Hauptzweig gemergt. Im Review prüfen wir Code, Szenenreferenzen und Prefab Änderungen. Für die Abstimmung nutzen wir Discord für Meetings und Screensharing. Eine WhatsApp Gruppe dient für kurze Absprachen und Erinnerungen. Feste Seeds und Debug Einblendungen helfen uns, Fehler reproduzierbar zu machen und denselben Levelstand gemeinsam nachzustellen.

## Build-Prozess
Wir erstellen Builds für Windows, Linux und macOS. Die Szenenreihenfolge wird in den Build Settings gepflegt, alle benötigten Prefabs, Assets und ONNX-Modelle sind im Projekt referenziert. Vor dem Export wählen wir die Zielplattform und erzeugen das Paket direkt aus Unity, sodass die erzeugten Builds ohne zusätzliche Nacharbeit lauffähig sind.