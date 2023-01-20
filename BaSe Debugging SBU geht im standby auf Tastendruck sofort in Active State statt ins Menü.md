---
tags: "Backup Server (BaSe)", bug
up: "Backup Server (BaSe)", bug
---

SBU Stand: 04d506c
BCU Stand: 48d5209

# Problembeschreibung

siehe Titel

# Weitere Beobachtungen

Display zeigt nicht "Waiting for blabla" an, sondern wird leer beim Runterfahren.

# Lösungsansätze

```python
def _initiate_shutdown_process(self):
self._logger.info("Shutting down")
self._sbu_communicator.send_human_readable_timestamp_next_bu(self._scheduler.next_backup_scheduled())
self._seconds_to_next_bu_to_sbu()
self._sbu_communicator.send_shutdown_request()
self.stop_threads()
self._shutdown_base()
```

Im obrigen Codebeispiel sind seit dem es mal funktioneirt hat die Zeilen hinzugekommen: <- damit solo gehts nimma. Die schuldige Zeile!
- self._sbu_communicator.send_human_readable_timestamp_next_bu(self._scheduler.next_backup_scheduled()) <- damit solo gehts noch
- self._seconds_to_next_bu_to_sbu()

Diese werden jetzt mal sukzessive auskommentiert und geschaut, wann es wieder geht

# Ursache

lag wahrscheinlich daran, dass die RTC in der SBU immer noch 1s ticks hatte, statt 32s. Damit hat die SBU die BCU sofort wieder augeweckt, wenn sie gerade schlafen war wegen der kurzen Anzahl an Sekunden/32.