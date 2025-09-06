## Game Engine & Tools

## Architektur (Klassenstruktur, Interfaces)

## ScriptableObjects & Events

## KI & ML-Agents

### Gegner-KI

Für die Entwicklung der Gegner-KI haben wir hauptsächlich **Unity ML-Agents** in Kombination mit **Reinforcement Learning (RL)** eingesetzt. Unity ML-Agents stellt eine Schnittstelle zwischen der Unity-Spielwelt und externen Python-basierten Trainingsskripten bereit und ermöglicht es, KI-Agenten in einer simulierten Umgebung zu trainieren.

#### Komponenten

- **Unity ML-Agents Toolkit:**  
  - Dient als zentrale Plattform zum Trainieren der Gegner.  
  - Unterstützt kontinuierliche und diskrete Aktionen → flüssige Bewegungen und physikbasierte Drehungen.  
  - Belohnungssysteme (Rewards) steuern das Verhalten der Agenten.  
  - Nach dem Training werden die Modelle im **ONNX-Format** exportiert und in Unity für die Echtzeit-Inferenz verwendet.

- **Python:**  
  - Steuert den Trainingsprozess außerhalb von Unity.  
  - Ermöglicht die Implementierung von Reinforcement-Learning-Algorithmen wie **Proximal Policy Optimization (PPO)**.

- **NumPy und PyTorch:**  
  - Werden für Datenvorverarbeitung und Netzwerkberechnungen verwendet.  
  - Besonders wichtig für komplexere Gegner wie **Ghost** oder **Finder**.

#### Wie wenden wir die Komponente an?

Durch diese Kombination konnten wir verschiedene Gegnerarten realistisch abbilden:  
- **Nahkampfgegner** wie Bigstalker verfolgen den Spieler flüssig.  
- **Fernkampfgegner** wie Shooter und Drone nutzen gezielte Projektilangriffe.  
- **Boss-Gegner** wie Spawnling oder Finder kombinieren trainierte Modelle für komplexe Fähigkeiten wie **Spawning** oder **adaptive Pfadfindung**.

---

### MiniGames

Für die MiniGames haben wir neuronale Netzwerke zur Klassifizierung von Spielerinteraktionen eingesetzt. Die Spiele **Digit Drawer** und **Glyph Drawer** ermöglichen es den Spielern, Zahlen oder Glyphen auf einem Canvas zu zeichnen, die anschließend von der KI erkannt werden.

#### Frameworks und Libraries

- **Unity Sentis / Tensor:**  
  - Verarbeitet die gezeichneten Bilder in Echtzeit innerhalb von Unity.  
  - Die KI liefert Wahrscheinlichkeiten für alle möglichen Ziffern oder Glyphen und erkennt so die korrekt gezeichneten Symbole.

- **Python & PyTorch:**  
  - Für das Training der Modelle außerhalb von Unity.  
  - Verwendet **Convolutional Neural Networks (CNN)**, um Ziffern und acht verschiedene Glyphenklassen zuverlässig zu klassifizieren.

- **ONNX-Format:**  
  - Nach dem Training werden die Modelle exportiert und direkt in Unity zur Echtzeit-Inferenz eingebunden.

- **Matplotlib / Confusion Matrix:**  
  - Dient zur Analyse der Klassifikationsleistung während des Trainings (Accuracy, Fehlklassifikationen).

- **Vortrainiertes MNIST-Modell:**  
  - Für die Ziffernerkennung im Digit Drawer wurde ein bereits vortrainiertes Modell verwendet, um die Klassifizierung zuverlässig und effizient zu gestalten.


## Versionierung & Zusammenarbeit

## Build-Prozess