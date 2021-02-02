# Game
In der Klasse Game.java befindet sich die gesamte Logik des Spieles.
Zuerst werden die Variablen initialisiert. Es ist anzumerken, dass der boolean pauseRunningThread dazu verwendet wird, den Thread anzuhalten, ohne ihn abrechen zu müssen.
Width und Height definieren die Zeilen und Spalten für die Zellen.

![](https://github.com/Fronz-Tec/gameOfLife/blob/master/src/ch/bbw/img/a.png)
 
## Thread
Dann wird die Variable runnerThread  wird dann als neuer Thread ausgeführt. Der Thread läuft solange, bis die Standardfunktion isInterrupted() true ausgibt und der Thread nicht angehalten wird.

![](https://github.com/Fronz-Tec/gameOfLife/blob/master/src/ch/bbw/img/b.png)
 
Innerhalb des Threads wird die Funktion calculateGeneration() aufgerufen, um die nächste Generation zu berechnen. Ausserdem wird mit der cellsChanging() Funktion überprüft, ob die Zellen sich verändern. Wenn sie sich nicht verändern, wird eine Textbox getriggert, welche den Nutzer darüber informiert, dass sich die Zellen nicht mehr verändern.
 
![](https://github.com/Fronz-Tec/gameOfLife/blob/master/src/ch/bbw/img/c.png)

Ansonsten werden die Zellen updatet und der Thread auf sleep() gesetzt, basierend auf die eingestellte Geschwindigkeit vom Slider in der UI. Standardmässig ist diese aber auf einer Sekunde.
 
![](https://github.com/Fronz-Tec/gameOfLife/blob/master/src/ch/bbw/img/d.png)

## cellsChanging()
Diese Funktion dient dazu, um zu überprüfen, ob sich die Zellen weiterhin verändern. Falls sich die Zellen nicht mehr ändern sollten, wird der Thread angehalten.
Um dies zu überprüfen, wird über die Zellen geloopt und der vorherige Zustand mit dem neuen Zustand verglichen. Sind diese unterschiedlich, wird der boolean cellsChanged mit dem Wert true überschrieben. Falls diese gleich sind, bleibt es false und triggert im Thread die Condition zum Anhalten und Anzeigen der Nachricht.
 
![](https://github.com/Fronz-Tec/gameOfLife/blob/master/src/ch/bbw/img/e.png)

## showGrid()
showGrid() dient dazu, die Zellen in der UI anzuzeigen. Wie bei anderen Funktionen loopt diese durch jede Zelle. Dann überprüft sie, ob die Zelle am Leben ist mittel isAlive().
Eine Condition überprüft ob showCellAge gesetzt ist. Diese wird über die UI gesetzt und zeigt an, wie alt die Zellen sind. Um den Zustand visuell darzustellen, wird Opacity verwendet, welche mit einer Formel dafür sorgt, dass ältere Zellen heller werden. Falls showCellAge nicht gesetzt ist, werden Zellen einfach rot dargestellt.

![](https://github.com/Fronz-Tec/gameOfLife/blob/master/src/ch/bbw/img/f.png)
 
Nicht lebende Zellen werden weiss gefärbt. Dabei wird die Opacity gesetzt, da die Funktion auch verwendet wird, wenn showCellAge gesetzt ist und es ansonsten vorkommt, dass die toten/nicht lebenden Zellen nicht mit der vollen Farbe angezeigt werden.

![](https://github.com/Fronz-Tec/gameOfLife/blob/master/src/ch/bbw/img/g.png)

 
## hasNeighbor()
hasNeighbor() dient dazu, in countNeighbors() zu überprüfen, ob die Nachbarzelle lebendig ist. Sie gibt entweder true oder false aus.

![](https://github.com/Fronz-Tec/gameOfLife/blob/master/src/ch/bbw/img/h.png)
 
## countNeighbors()
Die Funktion countNeighbors dient dazu, die Anzahl von den Nachbarn einer Zelle zu ermitteln. Dies dient dazu, um dann die Regeln von Conway’s Game of Life anzuwenden. Die Überprüfung erfolgt mit if Conditions, da mehrere zutreffen können.

![](https://github.com/Fronz-Tec/gameOfLife/blob/master/src/ch/bbw/img/i.png)
 
## calculateGeneration()
calculateGeneration() berechnet die Spiellogik. Die Funktion loopt durch jede einzelne Zelle und nimmt dann die Koordinaten der aktuellen Zelle und benutzt diese, um die Nachbarn mit der countNeighbors() Funktion zu berechnen.
 
![](https://github.com/Fronz-Tec/gameOfLife/blob/master/src/ch/bbw/img/j.png)

Die Zelle stirbt, wenn es einen oder keinen Nachbarn, oder mehr als drei Nachbarn gezählt wird. Dazu wird setNewState() auf false gesetzt.
 
![](https://github.com/Fronz-Tec/gameOfLife/blob/master/src/ch/bbw/img/k.png)

Falls die Zelle zwei Nachbarn hat, bleibt sie bestehen.

![](https://github.com/Fronz-Tec/gameOfLife/blob/master/src/ch/bbw/img/l.png)
 
Falls die Zelle exakt drei Nachbarn hat, wird eine neue Zelle erstellt.

![](https://github.com/Fronz-Tec/gameOfLife/blob/master/src/ch/bbw/img/m.png)
 
## updateCells()
updateCells aktualisiert die aktuelle Zahle mit der updateState()-Funktion.

![](https://github.com/Fronz-Tec/gameOfLife/blob/master/src/ch/bbw/img/n.png)
 
## Random()

![](https://github.com/Fronz-Tec/gameOfLife/blob/master/src/ch/bbw/img/o.png)

In der Funktion kann bei new Random() ein Seed mitgegeben werden, welcher dazu führt, dass eine Pseudo-Random Zahl erzeugt wird, welche basierend auf eine Formel, welche den Seed beinhaltet. Daher kommt es beim gleichen Seed immer auf das gleiche Resultat. Wenn kein Seed als Parameter mitgegeben wird, wird die aktuelle Zeit verwendet.

# Cell
## updateState()
Die updateState() Funktion dient dazu, den vorherigen Zustand und den neuen Zustand zu setzten, sowie das Alter der Zelle zu kalkulieren.

![](https://github.com/Fronz-Tec/gameOfLife/blob/master/src/ch/bbw/img/p.png)
 
Import Funktion
Die Import-Funktion dient dazu, Dateien mit den Seeds in die Applikation zu importieren. Die zu importierende Datei ist die, welche in der Export-Funktion exportiert wird und besteht aus 1er und 0er, die den Zustand der jeweiligen Zelle definieren. Diese sind nach den Reihen und Tabellen des zweidimensionalen Arrays der Zelle angeordnet
 
![](https://github.com/Fronz-Tec/gameOfLife/blob/master/src/ch/bbw/img/q.png)

In der Import-Funktion definiert einen neuen BufferedReader welcher auf den FileInputStream zugreift, welcher auf das File referenziert. Anschliessend wird der String «line» initialisiert, welcher dazu verwendet wird, durch die einzelnen Linien des ausgelesenen Files durchzugehen. Der while Loop wird so lange durchgeführt, bis keine neue Linie mehr im File vorhanden ist.
 
![](https://github.com/Fronz-Tec/gameOfLife/blob/master/src/ch/bbw/img/r.png)

Danach wird ein for-Loop verwendet, um den Zustand der Zellen entsprechend den Daten des Files zu setzen. Dabei ist eine «1» true, also eine lebende Zelle, während «0» den Wert false besitzt und demnach eine tote/nicht lebende Zelle ist. Der Zustand wird durch die updateState()-Funktion aktualisiert.

![](https://github.com/Fronz-Tec/gameOfLife/blob/master/src/ch/bbw/img/s.png)


# Export Funktion
In der Export-Funktion wird zuerst ein StringBuilder initialisiert und mit einem for-Loop  wird dann jede Zelle durchgegangen, um den Wert davon in den StringBuilder zu schreiben. Damit der Boolean als 1 oder 0, wird das «?1:0» verwendet.
Das \n im String dient dazu, dass neue Linien geschrieben werden.

![](https://github.com/Fronz-Tec/gameOfLife/blob/master/src/ch/bbw/img/t.png)
 
Anschliessend wird ein BufferedWriter mit einem FileWriter verwendet, um den String als neues File zu schreiben. Dabei wird zuerst ein neues File erstellt, dann der Stringbuilder zu einem String konvertiert und den String dann in das File geschrieben.
 
![](https://github.com/Fronz-Tec/gameOfLife/blob/master/src/ch/bbw/img/u.png)

