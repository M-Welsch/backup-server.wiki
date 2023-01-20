---
tags: "BaSe Session 14.07.2020: PWR_V3_2 aufgebaut, BPi aufsetzen"
up: "BaSe Session 14.07.2020: PWR_V3_2 aufgebaut, BPi aufsetzen", python
programmiersprache: python
---

Paketfile finden (Beispielsweise black)

```
python
>>> black.file
'/home/max/miniconda3/lib/python3.7/site-packages/black.py'
```

So ...

```
max@bananapi:~$ python
Python 2.7.16 (default, Oct 10 2019, 22:02:15)

max@bananapi:~$ python3
Python 3.7.3 (default, Dec 20 2019, 18:57:59)

max@bananapi:~$ pip --version
pip 18.1 from /usr/lib/python2.7/dist-packages/pip (python 2.7)

max@bananapi:~$ pip3 --version
pip 18.1 from /usr/lib/python3/dist-packages/pip (python 3.7)

0. python3
import sys
print('\n'.join(sys.path))
/usr/lib/python37.zip
/usr/lib/python3.7
/usr/lib/python3.7/lib-dynload
/home/max/.local/lib/python3.7/site-packages
/usr/local/lib/python3.7/dist-packages
/usr/lib/python3/dist-packages

0. sudo python3
import sys
print('\n'.join(sys.path))
/usr/lib/python37.zip
/usr/lib/python3.7
/usr/lib/python3.7/lib-dynload
/usr/local/lib/python3.7/dist-packages
/usr/lib/python3/dist-packages
```

Erkenntnisse aus diesem Block:

- Pakete, die in `/home/max/.local/lib/python3.7/site-packages` gespeichert sind, werden bei Ausführung mit `sudo` nicht gefunden!
- es muss nach wie vor `python3` aufgerufen werden

Müssen die Module dann mit `sudo pip3 install ...` installiert werden? Ja, siehe ...

```
pip3 install schedule
0. ImportError: cannot import name 'Scheduler' from 'schedule' (unknown location)

sudo pip3 install schedule
0. kein ImportError mehr!
```