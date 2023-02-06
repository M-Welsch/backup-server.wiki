---
tags: "BaSe HW rev3b", bug
up: "BaSe HW rev3b", bug
---
[[Base Hardware rev3b]]

# Beobachtung

Wenn der BPi mit der BaSe_PWR_V3_1 Platine verwendet wird und der BPi mittels `sudo shutdown -h now` heruntergefahren wird, zieht die Gesamte Baugruppe noch ca. 40mA.

Ohne den BPi zieht BaSe_PWR_V3_1 nur ca. 2mA.

# Untersuchung

## Test 1: Nur PWR verbinden

BPi wird nur über die Power-Leitung an der BaSe_PWR_V3_1 angeschlossen, dann heruntergefahren

### Beobachtung

Stromverbrauch geht auf ca. 2mA zurück -> BPi zieht keinen Strom mehr!

## Test 2: Nur 26pol Header verbinden

BPi wird nur über den 26pol Header angeschlossen. Dann wird Ruhestrom bei 12V gemessen

### Beobachtung

Zieht auch nur 2mA.

## Test 3: Ausangssituation nachstellen

BPi geplantermaßen anstecken, dann nach hochfahren direkt runterfahren

### Beobachtung

40mA Ruhestrom bei 12V.

BPi(Pin1, 3V3) = 2,4V

BPi(Pin10, RxD) = 3,1V

## Test 4: Durchschaltung Tx(AtTiny) -> Rx(BPi) unterbrechen

Ruhestrom 2mA -> Ursache gefunden!

# Lösung

Signal `EN_attiny_link` ausgehend von BPi(Pin22) steuert die TxD_attiny-Durchschaltung beim Analog-Switch. (Ursprünglich wurde bei präsenten 3,3V TxD vom Attiny automatisch zum BPi weitergeleitet)
