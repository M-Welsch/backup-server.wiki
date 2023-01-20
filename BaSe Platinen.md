[[BaSe Hardware Architektur]]

# Elektronik

[[Base Hardware rev3b]] (Unterschiede zwischen [[rev3a, rev3b](BaSe_rev3a_rev3b)). Hauptunterschiede: jetzt wieder mit BananaPi und SATA als HDD-Anbindung.

[[BaSe HW rev3a]]: erster Aufbau ohne LEGO, sondern mit Zukaufteilen und 3D-Druckteilen. Raspi 4 als SBC und USB 3.0 als Anbindung für die Festplatte. Allerdings fand ich das USB-Kabel störend, da dieses von außen wieder hätte in das Gerät geführt werden müssen, darum Umstieg auf SATA in rev3b.

[[BaSe HW rev2 (Ende 2018 - Anfang 2020)]]: Überarbeiteter Aufbau auf einer etwas bessern Lochrasterplatine und einem BananaPi. Dieser hat nämlich 1GBit Ethernet und SATA. Es sind zwei Taster dazu gekommen (für HMI) und es war nur noch ein 12V Netzteil nötig. 5V Schaltregler für BananaPi war auf der Platine drauf.

[[BaSe HW Vorentwicklung rev1 (2016)]]: allererster Prototyp aus Lego, einem <a href="https://de.wikipedia.org/wiki/Raspberry_Pi#/media/Datei:RaspberryPiModelBRev2.by.Philipp.Bohk.jpg">Raspberry Pi Revision 2 Model B</a>, dem ICY-BOX HDD-Gehäuse, einer Lochraster-Platine und einem simplen Python Skript. Es waren insgesamt drei Netzteile von Nöten: für den Raspi+Display, für den Motor-Treiber und für die Festplatte.

# Mechanik

[[BaSe rev3b Mechanik]]

# Vergleichsmatrix

| Revision | SBC                            | Anbindung HDD        |
| -------- | ------------------------------ | -------------------- |
| rev 3b   | BananaPi M1                    | SATA                 |
| rev 3a   | Raspberry Pi Model 4           | USB 3                |
| rev 2    | BananaPi M1                    | USB 2.0, später SATA |
| rev 1    | Rasperry Pi Revision 2 Model B | USB 2.0              |

# Bilder

## rev3

### [[Base Hardware rev3b]]

![[base hw rev3b.png]]

### rev3a

![[base hw rev3a.png]]

## rev2
![[base_hw_rev2.png]]
![[Base hw rev2 lego.png]]

## rev1

![[vlcsnap-2020-06-21-21h51m53s035.png]]