---
tags: "BaSe Architektur"
up: "BaSe Architektur"
---

# BPi

beim BPi ist der Pin 26 (GPIO_11/CS1) für die Versionserkennung da

| Version | Belegung |h
| rev2 | floating |
| rev3 (ab BaSe_PWR_V3_1) | über 0R auf GND |

#  [SBC](BaSe SBC-Funktionalität) (AtTiny) <font color="red">veraltet</font>

Beim SBC soll es einen Spannungsteiler geben, der einem ADC je nach Version andere Spannungen gibt. Dieser ist ab BaSe_PWR_V3_2 an `PA5` (ADC??) angeschlossen.

| Version | Belegung |h
| BaSe_PWR_V3_1 | floating |
| BaSe_PWR_V3_2 | N/A |

<font color="red">vNachtrag: die Versionserkennung gibt es nicht mehr. Der ADC wurde bei BaSe_PWR_V3_3 für die Messung der 3,3V-Schiene des BPi verwendet. BaSe_PWR_V3_2 wird entsprechend gepatcht.</font>