---
tags: "BaSe HW rev3b", baugruppe
up: "BaSe HW rev3b", baugruppe
---

# Schaltplan

[[BaSe_PWR_V3_1.pdf]]

# Projektdaten zum Stand der Ätzung

[[BaSe_PWR_V3_1.zip]]

# Bugs

- Idealer Diode fehlt der 47nF Kondensator zw. Drain und Vss (in [V3_2](BaSe_PWR_V3_2) behoben)
- `nLTC4359_SHDN` war nicht verbunden, weil das Signal am LTC anders hieß als am Mikrocontroller. Allerdings sollte der Mikrocontroller da auch nicht ohne Schutzbeschaltung ran, da an dem SHDN-Pin im Verpolungsfall böse negative Spannungen ankommen könnten! (in [V3_2](BaSe_PWR_V3_2) behoben). **Auf Testplatine gefädelt**
- `DIS_PWM_attiny` an Pin `PA5` vom AtTiny überflüssig, da es auch `Dis_PWM` am AtTiny gibt. Ersteres Signalwar eh mit nichts verbunden. In [V3_2|BaSe_PWR_V3_2]] ist Pin `PA5` jetzt für die [[Versionserkennung](BaSe_Versionserkennung) zuständig und ist auf GND. In zukünfigen Versionen wird hier ein Spannungsteiler sein.
- Bananapi sollte von selbst angehen, wenn SBC nichts anderes vorgibt. Sonst wird beim Flashen der BPi abgeschossen und Flashen kann nicht zum Ende kommen! Daher wurden in [V3_2](BaSe_PWR_V3_2) die Pulldown-Widerstände an Q2 und am EN-Pin des 5V Schaltreglers jetzt zu Pullups gemacht. **Auf Testplatine gefädelt**
- Die Signale Taster0 und 1 sollten über nMOS Transistoren an den BPi rangeführt werden. Ein aktivierter Pullup im AtTiny verursacht sonst einen Stromfluss in den ausgeschaltenen Bananapi.