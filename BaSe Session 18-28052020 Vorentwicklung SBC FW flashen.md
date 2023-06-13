---
tags: "BaSe Protokolle", protokoll
up: "BaSe Protokolle", protokoll
---

# Schritt 1: den richtigen UART Kanal freischalten

{{BaSe UART3 freischalten}}

# Schritt 2: AtTiny816 mit pyupdi und BPi-UART Flashen

Testschaltung aus [[AtTiny 816]] mit den Pins 8 und 10 (Tx und Rx) des BPi verbunden. In [[Bananapi UART]] habe ich festgestellt, dass ich auf diesen Pins Zeichen von `ttyS1` bekomme, daher habe ich dieses device-file im folgenden Befehl verwendet. Anfangs gab es Schwierigkeiten, siehe [[Anfaengliche Schwierigkeiten mit dem sbc-fw flashen ueber BPI-UART und pyupdi]], aber dann ging es - warum auch immer - mit dem Befehl

{{pyupdi_flashbefehl_mit_ttyS1}}

# Schritt 3: pyupdi als Modul im Skript verwenden

scheint so, als müsste man den Umweg über `subprocess` gehen: https://stackoverflow.com/questions/3781851/run-a-python-script-from-another-python-script-passing-in-arguments

## Testprogramm `test007_run_external_command.py`

[Dieses Programm](base_test007_run_external_command) soll testen, warum das Flashen über den daemon nicht funktioniert.

es liegt wohl daran, dass _root_ `pyupdi` nicht findet.

Workaround: es wird folgender Befehl zum flashen benutzt:

```python
sbc_flash_command = ['su','-','max','-c','pyupdi.py -d tiny816 -c /dev/ttyUSB0 -f {}'.format(sbc_fw_filename)] # fixme: why can pyupdi not be run as root?
outcome = run_external_command_as_generator_2(sbc_flash_command)
```

# Schritt 4: File-Upload in der Webapp testen

mit dem `werkzeug` Server geht es. (Commit d4050ed). Mit dem wsgi-Server leider nicht. Er darf die Datei nicht auf den Server schreiben.

Die Datei wird jetzt in den Ordner `/home/maxi/sbc_fw_uploads/` gespeichert (im Code wird der Ordner folgendermaßen festgelegt:

```python
application.config['SBC_FW_FOLDER'] = "{}/sbc_fw_uploads".format(os.path.dirname(os.path.dirname(os.path.dirname(os.path.abspath(file)))))
```

**Ergebnis** Die gesamte Strecke funktioniert, solange ein externer USB->UART Converter verwendet wird mit `ttyS1` geht es leider nicht!

# Letzter A-B-Vergleichsstand:

Flashen über Konsole mit dem [Befehl aus Schritt 2](pyupdi_flashbefehl_mit_ttyS1.md) funktioniert. Mit dem folgenden Code allerdings nicht:

```python
sbc_flash_command = ['su','-','max','-c','pyupdi.py -d tiny816 -c /dev/ttyS1 -f {}'.format(sbc_fw_filename)] # fixme: why can pyupdi not be run as root?
outcome = run_external_command_as_generator_2(sbc_flash_command)
```

Mit diesem Code auch: base_test007_ttys1_sbc_flashen_geht. Es funktioniert auch mit dem Workaround aus Schritt 3: base_sbc_flashen_ttys1_geht_mit_sudo

- BaSe wird nach wie vor mit _sudo_ ausgeführt, da sonst der Zugriff auf GPIO nicht funktioniert. I2C ließ sich lösen, indem max zur i2c-Gruppe hinzugefügt wird (Evtl musste noch die Berechtigung der i2c-device Files angepasst werden, dass die Gruppe auch drauf schreiben darf)
- pyupdi wird aus der sudo-Umgebung heraus mit `su - max -c pyupdi ...` gestartet, da _pyupdi_ mit `sudo` nicht gefunden wird.
- nachdem `ttyS1` einmal "falsch" verwendet wird, scheint es geblockt zu sein bis zum nächsten Reboot. Möglicherweise hilft das hier: https://unix.stackexchange.com/questions/355853/find-and-kill-the-process-that-is-using-a-serial-port

## Bringt ttyS1 zum Abstürzen

FW Flash Prozess via webapp und base aus commit `267b7d5`

## ttyS1 läuft stabil weiter

Skripte im Ordner test/sbc_fw_flashen/Vorentwicklung/ttyS1_laeuft_weiter:

1. Skript `echo_hi_via_su.py`

```python
from subprocess import run, Popen, PIPE, STDOUT

def send_string_via_ttyS1(message):
command = 'su - max -c "echo hiho > /dev/ttyS1"'
outcome = run(command, shell=True, stdout=PIPE, stderr=STDOUT)
0. print(outcome)

if name == "main":
send_string_via_ttyS1("hiho")
```

2. Konsolenbefehl (ohne sudo)

{{pyupdi_flashbefehl_mit_ttyS1}}

3. Konsolenbefehl mit sudo

```bash
sudo su - max -c "pyupdi.py -d tiny816 -c /dev/ttyS1 -f /home/maxi/test/sbc_fw_flashen/AtTiny816_Blink.hex"
```

4. Skript `flash_sbc_as_root_with_su.py`

```python
from subprocess import run, Popen, PIPE, STDOUT

def flash_sbc():
command = 'sudo su - max -c "pyupdi.py -d tiny816 -c /dev/ttyS1 -f /home/maxi/test/sbc_fw_flashen/AtTiny816_Blink.hex"'
outcome = run(command, shell=True, stdout=PIPE, stderr=STDOUT)

if name == "main":
flash_sbc()
```

# Endstand 28.05.2020. Workaround

Folgende Schritte sind nötig:

0. FW über die Webapp hochladen
0. BaSe Daemon beenden
0. Per SSH auf den BaSe aufschalten
0. Befehl `sudo python3 /home/maxi/base/sbc_interface/sbc_updater.py` ausführen. Dieser flasht die neueste FW (also die, die in Schritt 1 hochgeladen wird) auf den SBC
0. BaSe wieder starten

# Troubleshooting

wenn `pyupdi` mal wieder nicht zum Ende kommt und auch eine Ausgabe über `echo hi > /dev/ttyS1` zu nichts führt ist evtl. der Serielle Port blockiert. Siehe hier [[Troubleshooting Serial Port (zB ttyS1)]]

Wenn eine zweite Gegenstelle (zB der USB-UART Adapter zum Debuggen ;) kann's Probleme geben