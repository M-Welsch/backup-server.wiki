---
tags: "BaSe HW rev3b", baugruppe
up: "BaSe HW rev3b", baugruppe
---

# Projektdaten zum Stand der Ätzung

[[BaSe_HMI_V1_0.zip]]

# Bugs

- ~~ Display wird mit 5V betrieben, sollte aber 3,3V sein. Spannung ändern oder Levelshifter einführen!~~ Display kann nicht mit 3,3V betrieben werden. High wird allerdings schon ab ca. 2,4V erkannt, daher ist das betreiben mit 3,3V Logik kein Problem.
- Leitungen teils zu nah an Platinenrand. Fall nachgefeilt werden muss ist das kritisch!
- Vorwiderstand LED war auf 0R gesetzt! Im Schaltplan jetzt bei 56 Ohm. Auf dem Board korrigiert

# tests

{{!!groesse_x}}