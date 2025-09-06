## Dungeon-Generierung

## Gegner-KI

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


## Kampfmechaniken

## Rätsel-Mechaniken

## Items & Inventarsystem

## UI & Navigation

## Alternativen und Entscheidungen
