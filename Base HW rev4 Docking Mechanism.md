[[BaSe Hardware rev4]]

a Motor shall drive a threaded spindle which then drives a carriage back and forth. This carriage shall hold an USB-C connector. A mating connector is fixed at the end of the carriage's runway. It therefore connects and disconnects the USB-C connection. 
![[Pasted image 20221215195447.png|500]]
(image of an old version. No USB-C connection here)

# Endposition detection concept
for docking: the end-position can be determined by sensing a pin on the usb-C connector which has a connection to GND at the mating side. Normally its voltage shall be pulled high. Therefore when not mated, the voltage is high (due to the pullup), when docked, it is pulled low. Maybe the motor has to go on for a short amount of time to ensure proper connection.
for undocking we don't have this facility. However we can drive the carriage into a holster which must be hard enough to sense a significant rise in drive current. When the current reaches a threshold, it is considered undocked. Maybe combine this with a driving time.

# Motor
the motor has to be strong enough to perform the mating and overcome the friction.

### Requirements

#### Stepper motor or DC motor?
Pro DC motor
- cheaper
- simpler circuit: H-Bridge

Pro Stpper
- have some left over
- make a more robust impression

Conclusion: ... don't know yet. I'm waiting for other constraints.

#### which force is necessary?
The force has to be great enough to mate and unmate the [[Base HW rev4 USB Connection]] and overcome the friction
- mating forces:
	- Insertion force 6 - 20N @ 12,5mm per minute^[also for extr. force [[conn_usbc_socket_molex_2137160001]] or https://www.molex.com/pdm_docs/ps/2137160001-000.pdf]
	- Extraction force 8 - 20N @ 12,5mm per minute
	- => 20N max
- friction?
	- don't know how to estimate. Measure?
	- 10N maybe? Let's assume that for now

The motor has to have enough torque to bring 30N of linear force over the spindle. Use this formula^[[[Gewindespindel]] or https://tech.thk.com/de/products/pdf/de_b17_009.pdf].
![[Pasted image 20221214215524.png]]
- Fa = 30N
- R = 2mm
- therefore: $$ T = \frac{\eta \cdot F_a \cdot R}{2\pi} = \frac{70\% \cdot 20N \cdot 2\cdot 10^{-3}m}{2\pi} = 0,0044Nm$$
The motor needs to bring a torque of 0,0044Nm. The mechanical power it requires calculates by:
$$ P = T \cdot 2\pi \cdot n$$


#### Part Selection
N20: https://modellbau-schoenwitz.de/de/elektronikbauteile/motoren/getriebemotoren/mikro-getriebemotor-n20-1v-20v-verschiedene-drehzahlen
- Theoretical maximum continous power: 400mA * 12V = 4,8W
- Efficiency = 60% (just a guess)
	- 4,8W * 60% =  2,88W
- at N = 60rpm

$$ M = \frac {P}{2\pi \cdot n} = \frac {2,88W}{2\pi \cdot 60rpm} =\frac {2,88W}{2\pi \cdot \frac 1 s} = 0,458 Nm$$
based on the aforesaid assumptions (eta>60%, friction<10N) this motor would be sufficient.

# Driver Circuit
### Requirements
- Full Bridge
- Vin/Vout = 12V
- Pout >= 5W
	- Iout >= 416mA

nice to have:
- current limitation
- overcurrent alert signal

### Seletion
https://www.digikey.de/de/products/filter/energieverwaltung-pmic/motortreiber-steuerungen/744?s=N4IgjCBcpgTAnFUBjKAzAhgGwM4FMAaEAeygG0RYBmANgHYqAWEI6%2BgDlhctvYAZmrXmBrdYjKmHhUxjAKxywcsQvZyZrOfHh9lrGm3Zi6CRcbqMRY9gerc6YS52sHGo1jfF1r8dvEGUOnTwEKwhNDQagSEK3FR8sOJ83GBS7GBGRKnwdHLJRPIKiAXslnogjOxUdN4FkercjAxWRHk6%2BSB5qZmdsOmhnXmW3ApgAiMWNB1yFlRRchzz8NTzNjQDcux%2B5VMhtSAGJsXg9OsDIrn%2BKacLKbB5dB1w9I53pbl3vvQpkurnc4w%2BD0wEwtMDaHxxlkqHIJOCTDQerA%2BEorlkHFsAmATH4otiqPAaFi6FMLCkarAaOVsZwqeSdLFWLAHMsQABdIgABwALlAQABlbkAJwAlgA7ADmIAAvqwSUgQKhIJhcIQSOQQASiQMtZU7mNStdtudmXwPtCEg4fokzdbYGM7RkfpUaMcQZUaj9XAFkczHmJLel7HBkQMHDNEeSnE8LBlzrG1FGyuSqU0U7C3STRum5FwCowC0T0-L0RYC%2BSy9TgpS8dXvujliYUvwpFFEuwGD6%2Bgx9u3Y2Ju24A67JMPpO5KGaZuVkTYQQHPHnJ55e0DIhPZ5EkWuCQuiT613k91bWGvzcvTsftzZDaeb9fEcdNzo99IFyZVx2EBNLFQl%2BJpHnVhGGkFFZEAp8QL-f8oPucCmDbKD6xAR56ASMQ-0YRIMMkJ0hEkOx8LgJE5hBNtSJhHCQSfUiJCohoiL1IjbiI10cM2H16BAmd6C6MReL4NsBJ43IWkoXjKX43I4P0aTewkpFePiKT1CE3JKNk9RFNyQEVKwlTcyk%2BR-0UAxjkqKDe3Uagn2s3TNEwttrIYyhnJnZyrL-dYVHkDTKHSBB-wCnJrBBSFQviJF0kkH1orEvoQWRCLJI8RLe2ivoIqYCLhlSpggvdNtovkYwzRCMR4FzPgN0q%2B1-1qoDAlzJQKua3tavtVrEifWrlLCXM-NMagkVq%2BymvEAYhro-rxBq3M0xmkCusMmaWPGmYuqmTaiviGT-N2jcqktOJdCGE7Rh6eIFFywILHPBALBsex5DoHoLBmY53qDIgvs%2B%2BQXx%2B-6wzcQTnqmCdJlSMHsW4Dtgn2OHfHZLleUgAVhXFKVZRAABaLhoEVKBhQAVzVUhIAoZQ2WlGmgA

- DRV8220DRLR
	- https://www.digikey.de/de/products/detail/texas-instruments/DRV8220DRLR/15295783
	- minimalistic
	- cheap (0,85€ @ 1piece)
	- 20V/1A
	- Output Overcurrent Threshold = 1,76A after 11µs

# Electrical Connections
see [[Base HW rev4 USB Connection]]

# Mechanical Concept
A possibility to drive the carriage in the cleanest possible way would be to align the axis of the spindle with the axis of the usb connectors like this
![[concentric_driving.excalidraw|500]]

![[BaSe Docking Mechanis Overstaticness.excalidraw|500]]
# Tests
build a setup that continously docks and undocks the USB connection, measure the currents, times, to some extent the voltages and mount a usb-sticj. By that we test
- durability of the docking mechanics
- accuracy of the measurement circuitry
- reliability of the usb connection(s)

for that we need
- a mechanical assembly
- some pcbs

### PCBs
#### Motordriver test PCB
- has motor driver [[driver_motor_drv8220.pdf]] and circuitry on it
![[Pasted image 20230301141246.png|500]]
![[Pasted image 20230301141330.png|500]]
- PCBs and components are here and wait for the assembly
#### Tests possible
- current measurement accuracy
- over/undervoltage protection
- general evaluation of the [[driver_motor_drv8220.pdf|drv8220]]