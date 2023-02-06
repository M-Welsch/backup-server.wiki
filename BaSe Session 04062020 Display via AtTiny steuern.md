---
tags: "BaSe Protokolle", protokoll, avr
up: "BaSe Protokolle", protokoll, avr
---
[[Backup Server (BaSe)]]

https://www.openhacks.com/uploadsproductos/eone-1602a1.pdf

Nachdem es schwierig ist, ein verlässliches Datenblatt zu finden und die Rekonstruktionsversuche aus `lcd.py` aus dem bestehenden BaSe-Code sich auch als schwierig herausstellt, schneide ich jetzt die Initialisierungs-Sequenz des Displays vom BaSe mit.

Direkter Vergleich ergab, dass Logiksignale gleich sind. Es muss ein BPi -> ZIF Adapter her! Siehe: BaSe_Testplatine_BPi_ZIF

**Ergebnis der Untersuchung:** es war irgendwo auf der HMI-Platine eine unsaubere Lötstelle oder was weiß ich. Als ich das Display auf eine Stift-Buchsenleisten-Kombi angehoben habe, war das Problem jedenfalls nicht mehr da -> **kein SW-Problem**

Das hier ist vermutlich das richtige Datenblatt: https://www.crystalfontz.com/products/document/964/CFAH1602XYYHJP_v2.0.pdf