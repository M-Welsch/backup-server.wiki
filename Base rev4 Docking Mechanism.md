[[BaSe Hardware rev4]]

a Motor shall drive a threaded spindle which then drives a carriage back and forth. This carriage shall hold an USB-C connector. A mating connector is fixed at the end of the carriage's runway. It therefore connects and disconnects the USB-C connection. 
![[Pasted image 20221215195447.png|500]]
(image of an old version. No USB-C connection here)

## Motor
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
The force has to be great enough to mate and unmate the [[Base HW rev 4 USB Connection]] and overcome the friction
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