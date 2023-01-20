---
tags: "BaSe HW rev3b", "BaSe SBC-Funktionalität", BaSe_PWR_V3_2
up: "BaSe HW rev3b", "BaSe SBC-Funktionalität", BaSe_PWR_V3_2
---
[[Base Hardware rev3b]], [[BaSe_PWR_V3_2]]

Der Strom, der in den BaSe reinfließt, fließt durch den Shunt R1 mit 1mOhm. Der Spannungabfall wird über einen INA212 um den Faktor 1000 verstärkt und liegt dann an `V_meas` an. Anschließend wird es Tiefpass-gefiltert mit einer Grenzfrequenz von 10Hz.

- Der BaSe ist mit 5A abgesichert, wobei das Netzteil nur 4A liefern können sollte.
- 5A bewirken an 1m=Ohm einen Spannungsabfall von 5mV. Diese werden auf 5V abgebildet.
- Die interne Referenz im AtTiny sollte daher so hoch wie möglich gewählt werden.

![[BaSe PWR rev3b current measurement.png]]