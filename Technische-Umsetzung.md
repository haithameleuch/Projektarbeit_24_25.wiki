## Game Engine & Tools

## Architektur (Klassenstruktur, Interfaces)

## ScriptableObjects & Events
### Scriptable Objects:
Die Scriptable Objects in Unity sind Objekte von Klassen, die schon vor Programmstart erstellt werden können. Außerdem sind diese Objekte und auch Änderungen an ihnen persistent. Dadurch eignen sie sich gut dazu, Daten zu speichern, sind aber weniger sinnvoll für alle Anwendungen, in denen sich die Werte häufiger ändern. Für die Items haben wir Scriptable Objects für die Daten eines Items genommen, also den Namen etc., damit wir, um ein neues Item in die Spielwelt zu setzen, nicht komplett neue Objekte erzeugen müssen, sondern nur eine neue Referenz auf das Scriptable Objekt. Ein weiterer Vorteil daran ist, dass eine Item Änderung nur in diesem Scriptable Objekt gemacht werden muss und für alle Items dieses Typs gilt.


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

## Build-Prozess