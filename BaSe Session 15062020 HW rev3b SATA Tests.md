---
tags: "BaSe Protokolle", protokoll
up: "BaSe Protokolle", protokoll
---
[[Backup Server (BaSe)]]

# Hardware Konfiguration

- BaSe_PWR_V3_2
- BaSe_SATA_Adapter_HDD_V1_0
- BaSe_SATA_Adapter_Carriage_V1_1
- keine Gleichtaktdrossel/Ferritring in der Leitung
- Pistons mit "roher Gewalt" zusammengedrückt

![[BaSe_SATA_Test_Pistons.png]]

# Speed Tests

Es werden zwei Festplatten auf jew. zwei unterschiedliche Arten mit dem BPi verbunden: einmal über die Pistons, siehe [Bild](BaSe_SATA_Test_Pistons) und einmal über das <a href="https://www.amazon.de/ORICO-Hard-Drive-Docking-Station/dp/B01E4YE4V8/ref=sr_1_18?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&dchild=1&keywords=orico+3+5+docking+station&qid=1592252922&sr=8-18">Orico Festplattendock</a>.

In der SATA-Verbindung über die Pistons hat Impedanzsprünge auf den Leitungen zur Folge, deren Auswirkungen ermittelt werden sollen. Dazu steht als Gegenprobe das Orico Festplattendock da.

Mit diesem Programm wird der Speedtest gemacht. Quelle: https://www.shellhacks.com/disk-speed-test-read-write-hdd-ssd-perfomance-linux/

```bash
sudo hdparm -Tt /dev/sda

```

## Ergebnisse

| Festplatte               | Verbindung                                                                                                                                                                                                                         | `Timing chached reads ` | `Timing buffered disk reads` |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------- | ---------------------------- |
| Samsung, "Filme + Dokus" | Pistons, siehe [Bild](BaSe_SATA_Test_Pistons)                                                                                                                                                                                      | 369.65 MB/sec           | 81.51 MB/sec                 |
| WD 2.0TB Platte          | Pistons                                                                                                                                                                                                                            | 357.74 MB/sec           | 127.04 MB/sec                |
| Samsung, "Filme + Dokus" | <a href="https://www.amazon.de/ORICO-Hard-Drive-Docking-Station/dp/B01E4YE4V8/ref=sr_1_18?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&dchild=1&keywords=orico+3+5+docking+station&qid=1592252922&sr=8-18">Orico Festplattendock</a> | 334.78 MB/sec           | 81.48 MB/sec                 |
| WD 2.0TB Platte          | Orico Festplattendock                                                                                                                                                                                                              | 347.23 MB/sec           | 129.15 MB/sec                |
| WD 2.0TB Platte          | Orico Festplattendock                                                                                                                                                                                                              | 120 MiB/s               | mit RPi4                     |

## Fazit

keine nennenswerten Unterschiede erkennbar
