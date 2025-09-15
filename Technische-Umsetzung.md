## Game Engine & Tools
Wir haben das Projekt mit der Game Engine Unity 6 und in C# umgesetzt. Für die Kameraführung kommt Cinemachine zum Einsatz, damit sich Perspektivwechsel und Zielverfolgung ohne eigenen Kameracode sauber steuern lassen. Die Gegner und Minispiele nutzen trainierte ML-Agents Modelle, die als ONNX in Unity geladen und zur Laufzeit ausgeführt werden. Die Inhalte stammen aus eigenen Assets und kuratierten Asset-Paketen, die wir nach Kategorien wie Dungeon, Gegner und Items organisiert haben.

## Architektur (Klassenstruktur, Interfaces)
Das Projekt folgt der komponentenbasierten Architektur von Unity und ist nach Aufgabenbereichen in Ordnern gegliedert. Typische Bereiche sind Dungeon für Generierung und Datenmodell, Manager für Laufzeitsteuerung und Zustände, Controller für Eingabe und Spieleraktionen, Camera für Kameralogik, Spawning für das Platzieren von Inhalten, Interaction für Weltinteraktionen, Inventory und Items für Ausrüstung und Beute, Enemy für Gegner, MiniGame für die Zeichenrätsel, Saving für Persistenz, Shooting für Projektilsysteme sowie UI. Jede Komponente besitzt eine klar abgegrenzte Verantwortung und kommuniziert über Datenträger, Interfaces und Ereignisse, statt direkte Abhängigkeiten aufzubauen.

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
   - Alle erwarteten Glyphen als Liste von Indizes gespeichert.  
   - Jede Glyphe in Dictionary mit Namen (z. B. 0 → „air“).  
   - Spiel zeigt die Glyphe an, die gezeichnet werden soll.  
   - Nach erfolgreichem Zeichnen wird die Glyphe aus der Liste entfernt.

2. **KI-Klassifizierung (Classifier):**  
   - Bild wird auf 28×28 Pixel skaliert, in Graustufen konvertiert und normalisiert.  
   - Neuronales Netzwerk (Unity Sentis / Tensor) gibt Wahrscheinlichkeiten für alle Glyphen aus.  
   - Glyphe mit höchster Wahrscheinlichkeit → Vorhersage.

3. **Dataset:**  
   - 8 Klassen: „air“, „earth“, „energy“, „fire“, „light“, „power“, „time“, „water“.  
   - Pro Klasse: 250–500 Beispiele.  
   - Aufteilung: 80 % Training, 10 % Test, 10 % Evaluation.  
   - CNN: Faltungs- und Pooling-Schichten, gefolgt von voll verbundenen Schichten.  
   - Loss-Funktion: Cross-Entropy Loss, Optimizer: Adam (Lernrate 0,001).  
   - Modell als ONNX exportiert und in Unity eingebunden.

4. **Analyse:**  
   - Confusion Matrix → zeigt wenige Fehlklassifikationen.  
   - Trainingsgenauigkeit stabilisiert sich nach einigen Epochen bei fast 100 %.

5. **UI und Spielerfeedback:**  
   - Aktuelle Glyphe wird im UI angezeigt (z. B. „fire“).  
   - KI verarbeitet Bild in Echtzeit und zeigt Wahrscheinlichkeiten an.  
   - Fortschritt der Aufgaben wird angezeigt.  
   - Nach allen korrekten Glyphen → **Boss-Ram-Schlüssel** wird gespawnt.  
   - UI-Meldung: „You have the boss key!“  
   - Keine Glyphen mehr → „No Glyphs!“


## Versionierung & Zusammenarbeit
Wir arbeiten mit einem GitHub Repository. Aufgaben werden in einem Kanban Board gepflegt mit Spalten für Backlog, in Arbeit, Review und erledigt. Änderungen entstehen auf kurzen Feature Branches und werden per Pull Request in den Hauptzweig gemergt. Im Review prüfen wir Code, Szenenreferenzen und Prefab Änderungen. Für die Abstimmung nutzen wir Discord für Meetings und Screensharing. Eine WhatsApp Gruppe dient für kurze Absprachen und Erinnerungen. Feste Seeds und Debug Einblendungen helfen uns, Fehler reproduzierbar zu machen und denselben Levelstand gemeinsam nachzustellen.

## Build-Prozess
Wir erstellen Builds für Windows, Linux und macOS. Die Szenenreihenfolge wird in den Build Settings gepflegt, alle benötigten Prefabs, Assets und ONNX-Modelle sind im Projekt referenziert. Vor dem Export wählen wir die Zielplattform und erzeugen das Paket direkt aus Unity, sodass die erzeugten Builds ohne zusätzliche Nacharbeit lauffähig sind.