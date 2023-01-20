---
tags: "BaSe HW rev2 (Ende 2018 - Anfang 2020)"
up: "BaSe HW rev2 (Ende 2018 - Anfang 2020)"
---

Das Board bekommt über einen Hohlstecker 12VDC von einem externen Netzteil. Diese werden benötigt, um eine 3,5’’ Festplatte zu betreiben.

Daraus wird mit einem DC/DC Wandler (Recom R-78B5.0-2.0) 5V generiert, die dann direkt an den Banana-Pi gegeben werden.

Parallel dazu werden die 12V über einen Shunt geführt. Hinter diesem wird der Motortreiber und die Festplatte mit Strom versorgt. Ein 7809 generiert die 9V für den Motortreiber.