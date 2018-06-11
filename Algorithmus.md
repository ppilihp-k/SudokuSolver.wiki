# Algorithmus
## Die Initiale Idee 
Die Initiale Idee des Lösungsverfahrens nennt sich "Back Tracking". Bei desem Vorgehen werden prinzipiell alle möglichen Ergebnisse eines Problems nacheinander durchprobiert.
## Datenstruktur
Das Spielfeld besteht aus einem Raster mit 9 mal 9 Feldern, welches in 9 Quadranten aufgeteilt ist.
An jede Zeile, jede Spalte und jeden Quadranten hänge ich einen Bitvektor der Länge 9. Wird im Spielfeld ein Feld auf eine Zahl gesetzt, wird im Spalten-, Zeilen- und Quadrantenvektor die korrespondierende Zahl geflagt.
