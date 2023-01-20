---
tags: "BaSe Protokolle"
up: "BaSe Protokolle"
---

siehe auch [[Linux Service Files (für Systemd)]]

## Service-File erstellt

{{BaSe Service File}}

Anschließend testen und für den Autostart freischalten

```
sudo systemctl daemon-reload
sudo systemctl enable base
```

Funktioniert! SBC zeigt an, dass der base läuft