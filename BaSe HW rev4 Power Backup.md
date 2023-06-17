[[BaSe Hardware rev4]]

sometimes abbreviated as PBU

# Reason to exist (or to be thought of)
BaSe perfectly protects the [[BaSe Backup HDD]] when it's off, because it's docked off. It also doesn't dock when a storm is coming. However we cannot protect the [[BaSe Backup HDD]] when the power goes off while it is docked. Then a storm can unleash its full power.
Therefore we think about a solution that ensures that the Backup HDD is docked off when the power breaks down.

The most obvious concepts are
- having an electrical power backup, like a tiny USV
- preload the docking mechanism with a spring and have the base constantly work against it in order to stay docked. When power goes off, the spring will shoot the carriage back to the undocked position

since I'm an electrical engineer, I'm going with the first idea

# Requirements
## Bare minimum
- Provide enough power to
	- shut off the relays (cut power to [[BaSe Linux Unit]] and [[Backup HDD]])
	- undock
	- power the [[BaSe HW rev4 Microcontroller]] during that time
- be cheap :)

## Nice to have
- Provide enough power
	- all from above
	- shutdown the [[Backup HDD]] and [[BaSe Linux Unit]] gracefully
- be still cheap :D

# Concepts

## Have a small lithium Ion battery
advantages
- affordable batteries (5€, https://www.ebay.de/itm/204248515551) with 1800mA could provide enough energy to power BaSe for over 1min (calculation below)

disadvantages
- needs some kind of voltage regulator to adapt the battery voltage to the required 12V

Conclusion:
if we limit us to driving the motor into dock position, this should be possible. We only need limited voltage stability at 12V due to the relatively low current. We could also say the user needs to recharge the battery by hand from time to time. If we say that, we only need a DCDC converter that boosts up the voltage to 12V. However it's hard to say, because I'm just (educatedly) guessing the numbers here. Need investigation.
On the other hand, if the user needs to recharge the battery anyway, we can take one with a higher voltage (like 4s => 14,8V) and make 12V out of this. Then we can also provide the power to shutdown everything gracefully.

### Calculation
Assumptions
- Qbat = 1800mAh
- Vbat = 3,7V
- Vbase = 12V
- Ibase,max = 5A
- we need a DCDC-Converter to make 12V out of 3,7V. It has an efficiency of 80%

$$t_{PBU} = \frac {Q_{bat} \cdot V_{bat}}{V_{BaSe} \cdot I_{BaSe,max}} \cdot \eta_{DCDC} = 88s$$

### Subconcepts (with advantages and disadvantages)
- having a single cell battery (1s = 3,7)
	- advantages
		- simple charging circuit
	- disadvantages
		- needs "hardcore" booster that makes 12V out of 3,7V
- having a stack of more batteries (2s = 7,4V; 4s = 14,8V)
	- advantages
		- dcdc-converters are getting simpler
	- disadvantages
		- more expensive batteries
		- requires balancing circuit

## 9V block or similar
advantages
- easily replacable
- cheap
- no charging circuit required

disadvantages
- has to be replaced some time
- rated with 50mA or so: https://data.energizer.com/pdfs/522.pdf

## Capacitor Bank
let's assume the following (nothing measured yet!)
- Motor needs 200mA in average to perform undocking and moving away: Imotor = 200mA
-  it takes 2s: tdock = 2s
- the motor needs minimally 6V to move: Vmotor,min = 6V
- the capacitors are intially charged up to Uc,012V
- we can realistically source 2200µF capacitors for 1,50€ (like https://www.digikey.de/de/products/detail/chinsan-elite/UGS1C222MNN1020U/16497196)
- we neglect the energy necessary to switch off the relays and power [[BaSe HW rev4 Microcontroller]]

$$E_{motor} = I_{motor} \cdot t_{dock} \cdot \frac{V_{motor,min} + V_{motor,max}}2 = 0.2A \cdot 2s \cdot \frac{12-6}{2}V = 1.2Ws$$
The necessary capacitance is

$$ C = \frac{2E_{motor}}{U_{c,0}^2} = \frac{2 \cdot 1.2Ws}{(12V)^2} = 16,6mF$$

this would result in 8 of these 2200µF capacitors and 12€. They have a diameter of 10mm and would therefore occupy about 30x30mm pcb area

# Conclusion
- The 9V block doesn't make sense. 
- If we limit our Lithium Battery approach to provide only the power for undocking, then the Capacitor Bank approach wins the race. This should be the first thing we try.
- If we want to gracefully shut everything down, it would make most sense to have a 4s (14,8V) lithium battey with a step-down converter that makes 12V out of it and let the user take care of recharging it from time to time.