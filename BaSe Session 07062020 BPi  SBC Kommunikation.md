---
tags: "BaSe Protokolle", protokoll
up: "BaSe Protokolle", protokoll
---

https://electrosome.com/uart-raspberry-pi-python/

Diese SBC-Firmware sendet ein "Hallo" raus, wenn Button1 gedrückt wird [[BaSe_SBC_sends_serial_data_on_button1_press.hex]].

Mit Minicom Empfang der seriellen Daten testen

```
0. installieren
sudo apt-get install minicom

0. starten mit
minicom -b 9600 -o -D /dev/ttyS1

0. kommen ungültige - oder zumindest nicht die richtigen - Zeichen
ààààààààààààààààààààààààààààààààààààààà

0. mit Taktfrequenz-Angabe-Modifkation unten kommen die richtigen Zeichen
C:Hello
C:Hello
```
Im SBC-Quellcode folgendes anpassen

```c
// orginal:
0. define F_CPU 20000000
/* Gemessene Bit-Zeit: 640µs
empfangene Zeichen: ààààààààààààààààààààààààààààààààààààààà*/


// angepasst:
0. define F_CPU 3333333
/* Gemessene Bit-Zeit: 120µs
empfangene Zeichen: C:Hello*/
```
Tests mit Python:

```python
max@base:~/test$ python3
Python 3.6.7 (default, Oct 22 2018, 11:32:17)
[GCC 8.2.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import serial
>>> ser = serial.Serial()
>>> ser.baudrate = 19200
>>> ser.baudrate = 9600
>>> ser.port = '/dev/ttyS1'
>>> ser
Serial<id=0xb6853230, open=False>(port='/dev/ttyS1', baudrate=9600, bytesize=8, parity='N', stopbits=1, timeout=None, xonxoff=False, rtscts=False, dsrdtr=False)
>>> ser.open()
>>> ser.is_open
True
>>> ser.read_until()
b'C:Hello\r\n'
```

Einfaches Skript:

```python
import serial

ser = serial.Serial()

ser.baudrate = 9600
ser.port = '/dev/ttyS1'
ser.timeout = 10
ser.open()
res = ser.read_until() # default: reads until '\n'
print(res)
ser.close()
```

Angefangen, Testprogramm für die Serielle Kommunikation zu schreiben `test008_read_serial_communication_threads.py`

Update 19.07.2020: in commit `df52dac` kommt der `sbc_communicator.py` dazu, der genau wie oben angeführter Test008 funktioniert