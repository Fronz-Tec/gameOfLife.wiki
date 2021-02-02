Es soll ein Conway’s Game Of Life erstell werden mit Java. Das Ziel ist es, einen Algorithmus zu entwickeln, welche die Regeln des GoL einhält und basierend darauf die Zellen simuliert.
Die Aufgabe hat den Zweck, das Thema Algorithmen aufzugreifen und dieses in einer Applikation anzuwenden.

Prinzip von Conway’s Game Of Life
Conway’s Game Of Life ist im Grunde ein 0-Spieler-Spiel. Es spielt sich von alleine. Es ist mehr eine Simulation von Zellen, die sich vermehren, aber auch sterben können.

## Grundregeln Conway’s Game Of Life

•	Regeneration: Hat eine leere Zelle eine Anzahl von exakt drei Nachbarn, wird eine neue Zelle erschaffen.

•	Tod: Eine Zelle stirbt aufgrund Einsamkeit, wenn sie entweder einen oder keinen Nachbar hat. Auch stirbt sie, wenn sie mehr als vier Nachbarn hat, aufgrund von Überpopulation.

•	Überleben: Eine Zelle mit zwei oder drei Nachbarn überlebt.


## Aufgabenstellung

•	Die ganze Konsole, ist das Spielfeld. 

•	Der Zustand der Zellen beim Start soll von einem File eingelesen werden, durch Nutzereingabe, oder Zufall erstellt werden. 

•	Das Alter der Zellen soll optional (durch Tastendruck) als Farbe dargestellt werden.

•	Anfänglich soll ein Lebenszyklus eine Sekunde dauern.

•	Die Dauer eines Lebenszyklus soll über die Tastatur verkürzt oder verlängert werden können.
