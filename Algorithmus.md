# Algorithmus
## Die Initiale Idee 
Die Initiale Idee des Lösungsverfahrens nennt sich "backtracking". Bei desem Vorgehen werden prinzipiell alle möglichen Ergebnisse eines Problems nacheinander durchprobiert.
<br>
Wenn das Feld von 1 - 9 in Zeilen, wie in Spalten geht:
<br>
bool solve(int i, int j)<br>
{<br>
____if(i == 10) return testSudoku()<br>
____int k := 1<br>
____while(k <= 9)<br>
____{<br>
________sudoku[i][j] := k<br>
________int nexti := j == 9 ? i+1 : i<br>
________int nextj := j % 9<br>
________if(solve(nexti, nextj)) return true<br>
________k := k + 1<br>
____}<br>
____return false<br>
}<br>
## Datenstruktur
Das Spielfeld besteht aus einem Raster mit 9 mal 9 Feldern, welches in 9 Quadranten aufgeteilt ist.
An jede Zeile, jede Spalte und jeden Quadranten hänge ich einen Bitvektor der Länge 9. Wird im Spielfeld ein Feld auf eine Zahl gesetzt, wird im Spalten-, Zeilen- und Quadrantenvektor die korrespondierende Zahl geflagt.
![sudoku_bv](https://user-images.githubusercontent.com/20395144/41226843-054254ee-6d73-11e8-8edc-89c2ef7d2bf0.png)
Mit Hilfe der Bitvektoren kann in jedem Feld schnell bestimmt werden, welche Zahlen nicht eingesetzt werden können. Das hat zur Folge, dass nicht mehr alle Zahlen für jedes Feld überprüft werden müssen. Um zu testen, ob ein valides Spielfeld vorliegt, muss nur noch getestet werden, ob sich in allen Bitvektoren ausschließlich "1" befinden.