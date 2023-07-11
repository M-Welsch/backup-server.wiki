as part of the [[Backup Server (BaSe)]] development process

![[Pasted image 20230705093118.png]]

# Design Decisions
## Was passiert, wenn ein laufendes Backup abgebrochen wird oder ein Backup-Countdown angehalten / abgebrochen wird?
Options
- Dieses reguläre Backup einfach streichen und auf das nächste reguläre warten?
- Das verhinderte Backup nach X Minuten nochmal versuchen?
- Vorerst gar keine Backups mehr machen bis der Backup-Countdown wieder manuell fortgesetzt wird?

Zu Frage 1:
Verhaltensweise von BackupConductor und Scheduler sollten streng getrennt sein, d.h. Ein Backup-Abbruch ändert nichts an den geplanten Backups. Außerdem sollte ein geplantes Backup ersatzlos gestrichen werden, da sonst zwei Parteien in die Backup-Planung eingreifen würden. Dies sollte aber dem Scheduler vorbehalten sein. Generell ist also zwischen benutzergesteuerten Backups und zeitgesteuerten Backups zu differenzieren. Auch umgekehrt sollte ein zeitgesteuertes Backup automatisch ersatzlos abgebrochen werden, wenn gerade ein benutzergesteuertes läuft. Ein zukünftiges Feature könnte darüber hinaus auch eventgesteuerte Backups sein, die über den Scheduler Backups planen können, wenn neue Daten ins System kommen. Später könnte man auch implementieren, nicht immer ein volles Backup zu machen, sondern auch die eingeschlossenen Unterordner für ein Backup zu konfigurieren. Ist das der Fall, würde ein zeitgesteuertes Backup bei einem bereits laufenden, benutzergesteuerten Backup nicht verdrängt, sondern danach eingereiht werden, da ggf. andere Unterordner gesichert werden sollen als beim bereits laufenden.

## Wie machen wir den Heartbeat?
Options
- Client fragt, Server antwortet?
- Server broadcastet und Client nimmt zur Kenntnis?

Zu Frage 2:
Diese Frage wurde nicht abschließend geklärt. Tatsächlich wirft sich die Frage auf, ob überhaupt ein Heartbeat benötigt wird, um festzustellen, ob das Backend erreichbar ist. Theoretisch könnte man auch über die onConnect- / onDisconnect-Hooks der Websocketverbindung feststellen, ob eine Websocketverbindung besteht. Da aber aktuell die Verbindung über die Bedienzeit nicht aufrechterhalten wird, sondern für jede Anfrage neu aufgebaut wird, würde der Indikator immer aufblinken, wenn ein Befehl geschickt wird und nach Erhalt der Antwort wieder ausgehen. Um die Hooks zu diesem Zweck nutzbar zu machen, müsste man also doch den Implementierungsaufwand betreiben und die Websocketverbindung offenhalten. Auch beim Tabwechsel, mit dem aktuell ein Reload einhergeht, müsste man das ggf. berücksichtigen und vielleicht sogar eine Art Session-Logik implementieren. Bei der eigentlichen Frage, ob von einem "Ping-Pong" zu einem Server-Broadcast übergegangen werden soll, wenn man bei einem Heartbeat bleibt, kam die Idee auf, ob man diesen gar nicht über Websocket implementieren sollte, sondern über Server Sent Events. Diese sind ein Protokoll zur unidirektionalen Verbindung zwischen Server und Client und potentiell gut geeignet für einen Heartbeat. Sollte der Heartbeat die UI zu sehr belasten, könnte man ihn per Web Workers in einen Hintergrund-Thread verfrachten. Das ist sowohl mit SSE als auch mit Websockets möglich. Abschließend ist zu betonen, dass man den eigentlichen Zweck nicht aus den Augen verlieren darf, nämlich anzuzeigen, ob eine Interaktion mit dem Server zu gegebenem Zeitpunkt möglich ist. Das einfachste Mittel ist dabei zu bevorzugen, was der Heartbeat per Ping-Pong zu sein scheint, aber diese naive Technik belastet auch am meisten und kann potentiell bei der Ausführung von längeren Befehlen, wie einer längeren Datenübertragung, dazwischenfunken. Es wäre sogar denkbar, ganz auf den Indikator zu verzichten und nur im Fehlerfall, wenn bei einem Befehl keine Verbindung zustande kommt, einen Hinweis anzuzeigen (try-catch-Ansatz). Das wäre immer dann ein guter Ansatz, wenn man keine Echtzeit-Verbindung, z.B. den Log-Tail, benötigt.

## Hardwareprobleme werden entweder in Hardware behandelt oder landen im Error Log
-> Diagnose Tab komplett abschreiben
Zu Frage 3:
Generell wäre der Diagnose-Tab trotzdem nice-to-have, ggf. nochmal drüber nachdenken.

## Wie realisieren wir die Abfrage jetzt genau beim Laden eines Web-UI-Tabs?
- Sammelanfrage, die ins Backend gesendet und von ihm gesammelt beantwortet wird?
- Einzelne, unabhängige Anfragen für jedes Fragment?
Was ist einfacher? Hat die einfachere Lösung grobe Nachteile?
Einzelne Anfragen sind bestimmt einfacher zu implementieren, aber es kann Mikro-Lags zwischen den Ankünften der Info-Schnipsel geben, die sich visuell bemerkbar machen?
Einzelne Antworten muss es sowieso geben, außer man kann nur alle Fragmente geichzeitig (z.B. mit einem Speichern-Button) überschreiben.

Zu Frage 4:
Auch diese Frage konnte nicht abschließend geklärt werden. Die genaue Struktur der Schnittstelle ist u.a. auch davon abhängig, wie der Client-Code strukturiert wird. Analog zur Einteilung der BaseApplication in Einzelkomponenten auf dem neuen Schaubild steht die Einteilung des Web-Clients auch noch aus. Eine inhaltsspezifische Kommunikation zwischen korrespondierenden Komponenten wäre so denkbar. Da die Übertragung des gesamten Zustands per Heartbeat-Antwort künftig wegfällt und die initiale Befüllung der Seite beim Laden weiterhin über das Jinja-Template erfolgen wird, reduziert sich die Kommunikation voraussichtlich auf kleinteilige Anfragen nach einzelnen Daten oder höchstens kleinen Gruppen von Daten.
Um das Schema der Nachrichten zwischen Server und Client einheitlich zu halten, könnte man das JSON-Schema serverseitig definieren und clientseitig vom Server anfragen. Die Zuordnung zu den Seitenelementen passiert dann über Data Binding, z.B. über Custom Properties / Attribute.
-> Wir brauchen eine zentrale, genaue Dokumentation der Schnittstelle zwischen Client und Server. Ausgangspunkt ist das neue Schaubild, aber der Inhalt muss fertig ausgearbeitet, formalisiert und zentral abgelegt werden. ("OpenAPI für Websocket" -> Key-Name, Datentyp, ...)


### Anfrage an Chatgpt:
Hi. Is there a way in python to define a schema for json data, validate a json object and output a human-readable specification from the schema?

Yes, in Python, you can use the `jsonschema` library to define a schema for JSON data, validate JSON objects against the schema, and generate a human-readable specification from the schema. Here's an example of how you can achieve this:

1. Install the `jsonschema` library:
```python
pip install jsonschema
```

2. Define a schema:
```python
schema = {
    "$schema": "http://json-schema.org/draft-07/schema#",
    "type": "object",
    "properties": {
        "name": {
            "type": "string"
        },
        "age": {
            "type": "integer",
            "minimum": 0
        },
        "email": {
            "type": "string",
            "format": "email"
        }
    },
    "required": ["name"]
}
```

In this example, the schema defines an object with three properties: `name` (required string), `age` (integer with minimum value of 0), and `email` (string with email format).

3. Validate a JSON object against the schema:
```python
import jsonschema

data = {
    "name": "John Doe",
    "age": 25,
    "email": "johndoe@example.com"
}

try:
    jsonschema.validate(data, schema)
    print("JSON object is valid.")
except jsonschema.exceptions.ValidationError as e:
    print("JSON object is not valid.")
    print(e)
```

If the JSON object `data` conforms to the schema, the `validate` function will not raise an exception. Otherwise, it will raise a `ValidationError` exception with details about the validation failure.

4. Generate a human-readable specification from the schema:
```python
from jsonschema import Draft7Validator

validator = Draft7Validator(schema)

for error in validator.iter_errors({}):
    print(f"Validation error: {error.message}")

print("\nSchema specification:")
print(validator.schema)
```

In this example, `Draft7Validator` is used to iterate over the errors and print them. Additionally, you can print the complete schema specification by accessing the `schema` attribute of the validator.

Remember to adjust the schema according to your specific requirements. The `jsonschema` library supports various validation keywords to define complex schemas. You can refer to the library's documentation for more details: https://python-jsonschema.readthedocs.io/