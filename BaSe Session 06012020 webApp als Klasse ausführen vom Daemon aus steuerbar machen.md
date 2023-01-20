---
tags: "BaSe Protokolle", protokoll
up: "BaSe Protokolle", protokoll
---

# Ziel dieser Session

Der Daemon soll die Möglichkeit bekommen, die webApp zu starten und zu beenden.

# Fazit

Arbeite auf branch "webapp_to_class". Eher unpassend gewählt, nachdem diese Idee sich doch bissl zerschlagen hat.

noch nicht ganz so weit

## Kurzübersicht über die beiden fast-funktionierenden Varianten:

Variante 1: Commit db00970, gelöst nach "Dritte Idee", von oben

Variante 2: Commit bc7d561, daemon importiert "application"

```python
from base.webapp.index import application
```
und startet die webapp folgendermaßen

```python
def start_threads_and_mainloop(self):
self._logger.start()
self._hardware_control.start()
self._tcp_server_thread.start()
if self._autostart_webapp:
application.run(host='0.0.0.0')
```

# Protokoll

Diemal ohne Maximilian.

**Erste Idee:** ~~flask in Klasse packen: http://flask-classful.teracy.org/~~ lieber doch nicht. Müsste die komplette Webapp umschreiben ohne dass das eigentliche Begehr zu bekommen.

~~**Zweite Idee:** Shutdown über so eine Funktion: https://stackoverflow.com/questions/23554644/how-do-i-terminate-a-flask-app-thats-running-as-a-service~~


```python
from flask import request

def shutdown_server():
func = request.environ.get('werkzeug.server.shutdown')
if func is None:
raise RuntimeError('Not running with the Werkzeug Server')
func()

@app.route('/shutdown', methods=['POST'])
def shutdown():
shutdown_server()
return 'Server shutting down...'
```
~~jetzt kann die Webapp sich selber beenden, aber nicht von außen beendet werden. Löst das Problem auch nicht ganz ...~~

**Dritte Idee:** https://stackoverflow.com/questions/15562446/how-to-stop-flask-application-without-using-ctrl-c

```python
from werkzeug.serving import make_server

class ServerThread(threading.Thread):

def init(self, app):
threading.Thread.init(self)
self.srv = make_server('127.0.0.1', 5000, app)
self.ctx = app.app_context()
self.ctx.push()

def run(self):
log.info('starting server')
self.srv.serve_forever()

def shutdown(self):
self.srv.shutdown()

def start_server():
global server
app = flask.Flask('myapp')
...
server = ServerThread(app)
server.start()
log.info('server started')

def stop_server():
global server
server.shutdown()
```

der Server lässt sich ansprechen und man bekommt eine Webapp! Allerdings funktionieren weder "edit configuration" noch "control server". stdout-Ausgaben fehlen. (möglicher Lösungsansatz : [[Python: redirecting stdout]])

Im Test-Ordner habe ich einen quick-and-dirty-Server hingelegt, der zeigt, dass das Problem außerhalb der "BaSe"-Umgebung nicht auftritt.

Mögliche Lösungen

0. die Ursache finden und beheben (evtl. hilfreich für's debugging: [[Python: redirecting stdout]])
0. die webapp separat und unabhängig vom daemon starten. Das ist unter Umständen nicht die blödste Idee, da wir am Ende sowieso gunicorn und nicht werkzeug benutzen sollten.



