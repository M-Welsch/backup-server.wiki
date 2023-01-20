---
tags: "BaSe Software"
up: "BaSe Software"
---

`/etc/systemd/system/base.rsyncsrsyncervice` mit Inhalt

```
[Service]
Type=simple
User=root
WorkingDirectory=/home/maxi
ExecStart=sudo python3 base/

[Install]
WantedBy=multi-user.target
```

Zum aktivieren siehe [[Linux Service Files (für Systemd)]]

## Geht leider nicht immer

das obrige Service File hat mit Maximilian's Base funktioniert. Nicht aber mit Meinem. Debugging siehe: [[Base Sevice File Debugging]]