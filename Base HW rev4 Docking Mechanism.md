[[BaSe Hardware rev4]]

# Preface
this page describes the implementation using USB-C connectors. An alternative approach would be to use edge connectors. The following aspects came to mind
- There is variety of them out there. Samtec tested some of them for 1k cycles, see [[Steckverbinder Edge HSEC8]]
- Impedance can probably be controlled
- cheap because they only require one discrete part. The male part is just the edge of a pcb
- probably easier to mount
- free(ish) choice of pin count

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

# Bringup in hardware
see [[BaSe HW rev4 Bringup#Docking and Undocking]]

# Driving the Motor
Docking is a little harsh. The frame bends when undocking or docking happens. Shrinking down the functions and turning on compiler optimizations didn't help (even though it reacted very fast to endswitch pressing)
```c
pcu_returncode_e undock(void) {  
    _motorUndocking();  
    while (measurement_getEndswitch() == NOT_PRESSED) {;}  
    _motorBreak();  
    return pcuSUCCESS;  
}
```

the driver is connected to TIM1
![[Pasted image 20230907210826.png]]
Frequency seems to be a bit of a science. But to be fast I could start with 10kHz (https://electronics.stackexchange.com/a/242298 says 5-20kHz is probably a safe region). The ds for the [[driver_motor_drv8220.pdf#page=5]] says, it can follow up to 100kHz.

AF2 is needed to use the timer output. I gonna use PA8 as PWM modulator and PA7 as a constant voltage
![[Pasted image 20230907211529.png]]

```c
// halconf.h
#if !defined(HAL_USE_PWM) || defined(__DOXYGEN__)  
#define HAL_USE_PWM                         TRUE  
#endif

// mcuconf.h
#define STM32_PWM_USE_TIM1                  TRUE

// board.h
PIN_MODE_ALTERNATE(MOTOR_DRV1) |         \  
PIN_MODE_ALTERNATE(MOTOR_DRV2) |         \

#define VAL_GPIOA_AFRL              ...
                                     PIN_AFIO_AF(MOTOR_DRV2, 0U))  
#define VAL_GPIOA_AFRH              (PIN_AFIO_AF(MOTOR_DRV1, 2U) |        \
```

- [x] implement PWM motor driving 🔼 🛫 2023-09-08 ✅ 2023-09-08

## Idea for improvement
use `static time_measurement_t sett, gett;` instead of timeout that counts runs of the while loop in `dock` and `undock`, see /home/max/Workspaces/private/base-pcu/ChibiOS/testhal/STM32/STM32F1xx/RTC/main.c for reference