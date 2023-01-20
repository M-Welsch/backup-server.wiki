---
up: 
---

aus `cat /var/log/syslog`

```
Sep 23 08:58:58 localhost systemd[1]: /etc/systemd/system/base.service:5: Executable path is not absolute: sudo /usr/bin/python3 base/
```

Dieses hier tut ansatzweise

```
[Service]
Type=simple
User=root
WorkingDirectory=/home/maxi
ExecStart=/usr/bin/python3 /home/maxi/base/

[Install]
WantedBy=multi-user.target
```

Allerdings kommt das bei `journalctl -u base`

```
Sep 23 09:04:45 base systemd[1]: Started base.service.
Sep 23 09:04:46 base python3[1819]: Traceback (most recent call last):
Sep 23 09:04:46 base python3[1819]:   File "/usr/lib/python3.6/runpy.py", line 193, in _run_module_as_main
Sep 23 09:04:46 base python3[1819]:     "main", mod_spec)
Sep 23 09:04:46 base python3[1819]:   File "/usr/lib/python3.6/runpy.py", line 85, in _run_code
Sep 23 09:04:46 base python3[1819]:     exec(code, run_globals)
Sep 23 09:04:46 base python3[1819]:   File "/home/maxi/base/main.py", line 1, in <module>
Sep 23 09:04:46 base python3[1819]:     from run_base import main
Sep 23 09:04:46 base python3[1819]:   File "/home/maxi/base/run_base.py", line 6, in <module>
Sep 23 09:04:46 base python3[1819]:     from base.daemon.daemon import Daemon
Sep 23 09:04:46 base python3[1819]:   File "/home/maxi/base/daemon/daemon.py", line 12, in <module>
Sep 23 09:04:46 base python3[1819]:     from base.schedule.scheduler import BaseScheduler
Sep 23 09:04:46 base python3[1819]:   File "/home/maxi/base/schedule/scheduler.py", line 1, in <module>
Sep 23 09:04:46 base python3[1819]:     from schedule import Scheduler as Scheduler
Sep 23 09:04:46 base python3[1819]: ImportError: cannot import name 'Scheduler'
Sep 23 09:04:46 base systemd[1]: base.service: Main process exited, code=exited, status=1/FAILURE
Sep 23 09:04:46 base systemd[1]: base.service: Failed with result 'exit-code'.
```

Schedule befindet sich in

```
>>> import schedule
>>> dir(schedule)
>>> schedule.file
'/home/maxi/.local/lib/python3.6/site-packages/schedule/init.py'
```

Zum Testen, welche Importpfade das service-File kennt, habe ich ein Skript geschrieben, das die Pfade rausschreibt und das Service-File so angepasst, dass es das ausführt


```python
import sys
print('\n'.join(sys.path))
```

Ausgabe aus `journalctl -u base`

```
Sep 23 09:14:50 base python3[1928]: /home/maxi/test
Sep 23 09:14:50 base python3[1928]: /usr/lib/python36.zip
Sep 23 09:14:50 base python3[1928]: /usr/lib/python3.6
Sep 23 09:14:50 base python3[1928]: /usr/lib/python3.6/lib-dynload
Sep 23 09:14:50 base python3[1928]: /usr/local/lib/python3.6/dist-packages
Sep 23 09:14:50 base python3[1928]: /usr/local/lib/python3.6/dist-packages/sysdmanager-0.1.1-py3.6.egg
Sep 23 09:14:50 base python3[1928]: /usr/local/lib/python3.6/dist-packages/pyupdi-0.0.0-py3.6.egg
Sep 23 09:14:50 base python3[1928]: /usr/local/lib/python3.6/dist-packages/pyserial-3.4-py3.6.egg
Sep 23 09:14:50 base python3[1928]: /usr/local/lib/python3.6/dist-packages/pylint-2.5.2-py3.6.egg
Sep 23 09:14:50 base python3[1928]: /usr/local/lib/python3.6/dist-packages/intelhex-2.2.1-py3.6.egg
Sep 23 09:14:50 base python3[1928]: /usr/local/lib/python3.6/dist-packages/toml-0.10.1-py3.6.egg
Sep 23 09:14:50 base python3[1928]: /usr/local/lib/python3.6/dist-packages/mccabe-0.6.1-py3.6.egg
Sep 23 09:14:50 base python3[1928]: /usr/local/lib/python3.6/dist-packages/isort-4.3.21-py3.6.egg
Sep 23 09:14:50 base python3[1928]: /usr/local/lib/python3.6/dist-packages/astroid-2.4.1-py3.6.egg
Sep 23 09:14:50 base python3[1928]: /usr/local/lib/python3.6/dist-packages/wrapt-1.12.1-py3.6-linux-armv7l.egg
Sep 23 09:14:50 base python3[1928]: /usr/local/lib/python3.6/dist-packages/typed_ast-1.4.1-py3.6-linux-armv7l.egg
Sep 23 09:14:50 base python3[1928]: /usr/local/lib/python3.6/dist-packages/six-1.14.0-py3.6.egg
Sep 23 09:14:50 base python3[1928]: /usr/local/lib/python3.6/dist-packages/lazy_object_proxy-1.4.3-py3.6-linux-armv7l.egg
Sep 23 09:14:50 base python3[1928]: /usr/lib/python3/dist-packages
```

Wie fügt man den Pfad `/home/maxi/.local/lib/python3.6/site-packages` diesem sys.path hinzu??

Folgende Code-Zeilen am Anfang des Daemon eingefügt.

```
import sys
sys.path.append("/home/maxi/.local/lib/python3.6/site-packages")
0. Debugging systemd service file
```