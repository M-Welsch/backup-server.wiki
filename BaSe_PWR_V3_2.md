[[Base Hardware rev3b]]

# Schaltplan

[[BaSe_PWR_V3_2.pdf]]

# Projektdaten bei Bestellung

[[BaSe_PWR_V3_2_KiCAD.zip]]

# Fertigungsdaten

[[BaSe_PWR_V3_2-Fabrication.zip]]

# 3D Modell

[[BaSe_PWR_V3_2.step]]

# Bugs

## BPi Heartbeat ist nicht verdrahtet

- Muss **gepatcht** werden: SBC/PB5 U5/6 an M1/24 (Heartbeat) über 10k
- In V3_3 muss das wieder richtig verdrahtet sein
- Im Schaltplan für BaSe_PWR_V3_3 korrigiert

## kein Serienwiderstand an BPi_RxD

- Muss **gepatcht** werden: Signal RxD_BPi aufgetrennt und 10k eingesetzt.
- Im Schaltplan für BaSe_PWR_V3_3 korrigiert

Anm:<br>
Ein Widerstand zwischen Analog-Switch und BPi(RxD) sollte das Problem mit den Stromrückflüssen lösen, siehe BaSe_PWR_V3_1.

## +3V3 kann vom SBC nicht gemessen werden

- SBC/PA4 (urspr. `Version`) U5/3 über 10k an +3V3 angeschlossen
- Im Schaltplan für BaSe_PWR_V3_3 korrigiert

Anm:<br>
Damit kann der SBC feststellen, ob der BPi noch läuft oder nicht.

## Bohrlöcher alle zu klein!

- muss behoben werden. Aufbohren geht nur zum Teil!qq