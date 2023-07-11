[[BaSe Hardware rev4]]

# 5V SMPS
In the following I compared two [[Buck Converter Modul]]s (containing the LM2596 as adjustable variant - adjusted to 5V) .
1. Channel 1, yellow curve: with original Diode SS34
2. Channel 2, blue curve: diode from BaSe
all other components are the same

no Load
![[Pasted image 20230608134831.png]]

2A load
![[Pasted image 20230608134812.png]]

the thermal readings were about the same for both.

## Conclusion
with the original diode (SS34) it performs a little better. Less ripple in load condition

# USB
there were crossed lines, see [[BaSe HW rev4 Bugs#Crossed Lanes on USB3 connection]]

PCU is being recognized as such. After we fixed the clock, see here: [[BaSe HW rev4 Microcontroller#Clock Source]]
![[Pasted image 20230610003806.png]]

# Reverse Polarity Protection Power Input
![[Pasted image 20230610210025.png|250]]

with open circuit behind Q1 (nothing populated!), there was a -324mV Peak when connecting -12V to the Power Input
![[Pasted image 20230610210159.png]]
- when connecting a Load (100 Ohms to 3 Ohms), no negative spike was measurable
- when connecting a (leaded) 220µF input electrolytic cap, no spike is measuable

Test assembly for test under load
![[Pasted image 20230611231150.png|800]]

Capacitor:
![[Pasted image 20230611231226.png]]

## Conclusion
- safe

# Vin Measurement
![[Pasted image 20230610211826.png]]
- mapping works

## Reverse Polarity
- when applying -12V it maps to -200mV. That's understandable since D2 starts conducting at -300mV
	- safe, since we may apply voltages down to -0.3V to any pin (except for BOOT)

## Response time
with the original values the step response (after unplugging 12VDV)
![[Pasted image 20230613211617.png]]
changing the capacitor to 1nF and then 100pF doesn't change much. Reason is not clear to me. Neither the Schottky Diode nor the Oscilloscope's probe should introduce a significant capacitance. Downsizing the resistors to 1/10 would surely improve this, but the current consumption would go from 97µA to about 1mA.
While I think that a fast response time is more crucial than a lower power consumption by 900µA, I don't like the solution. The measurement circuit then consumes more power than the MCU itself!
Need clear requirement here!

# Overvoltage Protection
doesn't work [[BaSe HW rev4 Bugs#Overvoltage Protection doesn't work]]

# Motor driver
works