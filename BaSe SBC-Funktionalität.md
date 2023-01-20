---
tags: "BaSe Architektur"
up: "BaSe Architektur"
---

# Grundsätzliches

- Verbindung zum bananapi über UART
- Übernimmt Steuerung von Display
- kann parallel zum BPi die Tasten auswerten
- kann per ADC den Gesamtstrom messen, den das Gerät aufnimmt
- Es gibt ein [Heartbeat Signal](BaSe BPi Heartbeat), das dem SBC Aufschluss darüber gibt, ob der BPi noch ordnungsgemäß funktioniert

## Displayanbindung

wir benutzen nach wie vor ein 4bit Parallel-Port Display.

- Die Dimmungs-PWM wird über TCB gesteuert

{{BaSe Codebuch SBC Signale}}

## Shutdown Prozess

0. BPi sendet Shutdown Request
0. BPi sendet aktuellen Zeitstempel
0. BPi sendet nächsten Backup-Zeitpunkt
0. SBC bestätigt (wie auch immer genau ..)
0. BPi initiert Shutdown
0. SBC wartet, bis HB weg ist
0. SBC wartet, bis die 3,3V-Schiene weg ist
0. SBC schaltet BPi Powerswitch aus
0. SBC schaltet SMPS 5V0 ab
0. SBC programmiert die RTC, damit er zur gewollten Zeit geweckt wird
0. SBC legt sich auch schlafen (evtl soll die HMI LED dann alle paar Sekunden mal kurz aufblitzen)

## 3,3V-Überwachung

Die 3,3V Schiene, die auf dem BPi aus den 5V generiert wird, wird zu 0V, sobald der BPi heruntergefahren ist. Über die Messung dieser Spannung kann der SBC feststellen, ob der BPi noch läuft.

## Heartbeat Überwachung

Der BPi lässt im 100 Hz Takt den Pin24 togglen. Der SBC muss die Zeit zwischen den Flanken messen. Wenn es zu lang dauert, weiß der SBC, dass das BaSe-Programm nicht mehr läuft.

Der Timeout beträgt ca. 200ms. Mithilfe dieser Formel lässt sich aus der Taktfrequenz und dem Prescaler ein Registerwert berechnen, der dem gewünschten Timeout entspricht. Im Vorliegenden Fall wäre es `TCA0.SINGLE.PER = 0xA2B (= 2603)`

[img[attiny816_tca_irq_timeout]]