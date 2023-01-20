---
tags: "BaSe HW rev2 (Ende 2018 - Anfang 2020)"
up: "BaSe HW rev2 (Ende 2018 - Anfang 2020)"
---

Der Motor-Treiber besteht aus einer diskret aufgebauten H-Brücke, siehe [Abbildung unter dem Block ](base_motortreiber.png). Die Gates werden von nMOS-Transistoren getrieben. Ein HIGH an dem linken BS170 führt zu V(Motor_L) = 9V an Motor_L, ein LOW zu V(Motor_L) = 0V

[img[base_motortreiber.png]]

Die [Abbildung unten](base_motorlogik.png) zeigt die Sicherheitslogik, die ein Verfahren der Dock-Mechanik nur im sicheren Zustand ermöglichen soll.
Die HWCTRL kann die Signale Motordriver_L und Motordriver_R setzen. Diese werden jew. Mit $$ \overline{SW\_HDD\_On} $$ und $$ \overline{Sensor\_Docked}$$ bzw. $$ \overline{Sensor\_Undocked}$$ verundet. Das bedeutet, dass an einem der Motor-Pole nur dann Spannung anliegen kann, wenn die Festplatte nicht mit Strom versorgt wird (wenn  $$ \overline{SW\_HDD\_On}$$ == 1) und der entsprechende Endschalter nicht gedrückt ist. Damit soll verhintert werden, dass die HDD in eingeschaltenem Zustand abgedockt wird und die Mechanik weiter in die Endposition fahren kann.

[img[base_motorlogik.png]]