	[[BaSe Hardware rev4]]

for all [[BaSe HW rev4 Microcontroller]] related stuff, see [[STM32F070RBT6 USB]]

# Connectors
we have four Connectors in total (see sketch below)

| PCB               | role                          | Type         | MPN               | Comment                                     |
| ----------------- | ----------------------------- | ------------ | ----------------- | ------------------------------------------- |
| BaSe Static PCB   | interface with SBC (eg Raspi) | USB 3 B      |                   | cannot be USB C, cannot satisfy flip-safety |
| BaSe Static PCB   | interface with carriage       | USB C Plug   | 1054440011        |                                             |
| BaSe Carriage PCB | interface with static PCB     | USB C Socket | RAHPCUC31AU1TR_CD |                                             |
| BaSe Carriage PCB | interface with External HDD   | USB 3 A      | SS-52000-001                  | most external HDDs have that                |
![[Pasted image 20230305202601.png|800]]

## Requirements for interface with External HDD
USB-A Connector on BaSe Carriage PCB: https://www.digikey.de/de/products/detail/stewart-connector/SS-52000-001/7902374?s=N4IgTCBcDaIASDgCAykgtAVjABh6nBGBOEAXQF8g

## Requirements for the docking connectors
- USB-C
- USB >= 3.0 (needs all 24 pins, may connectors only have 16+8 blind ones, like [[conn_usbc_socket_molex_2137160001]])
- horizontal
- 5k mating cycles (about 14 years of daily backups)
- THT reinforcement pins
- MCAD and ECAD Models available
- manually solderable

Plug: [[conn_usbc_plug_molex_1054440011]], https://www.digikey.de/de/products/detail/molex/1054440011/6173183
Socket: [[conn_usbc_socket_RAHPCUC31AU1TR_CD]]^[historically I have looked at this as well, but is was only USB 2.0 compatible. [[conn_usbc_socket_molex_2137160001]]]

Samples have been ordered [[BaSe Einkauf#2022-12-14 Digikey]]

# Electrical Connections
![[Base HW rev 4 USB Connection 2023-02-26 20.31.24.excalidraw]]
## Stator Side (big PCB)
Plug: [[conn_usbc_plug_molex_1054440011]], https://www.digikey.de/de/products/detail/molex/1054440011/6173183

## Carriage side (small PCB)
- socket here because then the PCB can be a little lower

# Voltage sensing
this network gives different voltages depending on which voltage rails are present. This way, the [[BaSe HW rev4 Microcontroller]] can detect faults on the voltage rails.

| 12 V present | 5V present | voltage at supply_sense |
| ------------ | ---------- | ----------------------- |
| false        | false      | 0V                      |
| false        | true       | 1V                      |
| true         | false      | 2V                      |
| true         | true       | 3V                      |

![[Pasted image 20230303231458.png]]
## Dimensioning of the Resistors R1-3
Condition 1: 3V if both rails are present
$$V_s = \frac {\frac {R_3} {R_1} 5V + \frac {R_3} {R_2} 12V} {1+ \frac {R_3} {R_1} + \frac {R_3} {R_2}} \overset{!}{=} 3V \iff 3V = R_3 \left(\frac {2V}{R_1} + \frac {9V}{R_2}\right)$$
Condition 2: 2V if only 12V is present 
- +5V = 0V => R1 parallel to R3
$$ V_s = \frac {R_3 || R_1}{R_3 || R_1 + R_2} \cdot 12V \overset{!}{=} 2V \iff R_2 = 5 \left(R_3||R_1\right)$$
Condition 3: 1V if only 5V is present
- +12V = 0V => R2 parallel to R3
$$ V_s = \frac {R_3 || R_2}{R_3 || R_2 + R_1} \cdot 5V  \overset{!}{=} 1V \iff R_1 = 4 \left(R_3||R_2\right)$$
Condition 4: R3 = 10k (just a random round value)

```python
from sympy import symbols, Eq, solve

r1 = symbols('r1')
r2 = symbols('r2')
r3 = symbols('r3')

c1 = Eq(r3*(2/r1+9/r2),3)
c2 = Eq(5*(r3*r1)/(r3+r1),r2)
c3 = Eq(4*(r3*r2)/(r3+r2),r1)
c4 = Eq(r3,10e3)

solve([c1,c2,c3,c4],[r1,r2,r3])
#[(31666.6666666667, 38000.0000000000, 10000.0000000000)]
```