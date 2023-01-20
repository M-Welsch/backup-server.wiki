---
tags: "BaSe Protokolle"
up: "BaSe Protokolle"
---

- Armbian (Buster) runtergeladen: https://www.armbian.com/bananapi/
- Auf SD-Karte flashen:

```
sudo dd if=Armbian_20.05.2_Bananapi_buster_current_5.4.43.img of=/dev/mmcblk0 bs=4M status=progress
```

- Eingeloggt mit Standarduser/pw: `root/1234`. Geändert in `Eimer5`
- User `max:test123` erstellt
- Verzeichnisse erstellt
  - sudo mkdir /media/BackupHDD
  - sudo mkdir /media/ServerHDD




- [[BPi.GPIO]] installiert
- `sudo pip3 install schedule smbus`
- `sudo apt-get install python3-paramiko nginx flask gunicorn3 python3-serial`
- UART2 freigeschalten (lt [Protokoll](BaSe Session 18-28.05.2020: Vorentwicklung SBC FW flashen) sollte es UART3 sein, aber das stimmt hier warum auch immer nicht). Die Signale kommen hier über `echo hi > /dev/ttyS2` raus


Im Nachhinein erstellt

- [[BaSe Installations-Skript]]

# Neu gewonnene Erkenntnisse

- richtiger Weg zum Pakete Installieren: mit `sudo pip3 install ...` siehe [Untersuchung](BaSe Python Pakete Installieren Untersuchung)

## Randbemerkung zu virtuellen Umgebungen

- Info: [[Miniconda Installation fehlgeschlagen]]
- Info: venv wollte ich benutzen, hat hier aber nicht so richtig funktioniert
