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
The following image shows the real circuit on the left and then the equivalent circuits. The cases are dereferenced below. The basic idea is the following
- Vsense line is connected to the pullup resistor R1. Therefore, if nothing else is connected, we measure 3,3V (case1)
- when we dock, we attach R2, R3, R4 to Vsense. The system is powered off, therefore the 5V and 12V lines are connected to GND over the Relais
	- when all is good, we measure 0.3V (case2)
	- if one or both of the voltage rails are broken, we measure around 0,7V. We don't go on if this happens
	- if both voltage rails are already on (can happen in error cases) we measure 2,64V immediately
- after that, we power on
	- when all is good, we measure around 2,64V
	- if any rail is missing, the voltage is lower than that -> error
![[Pasted image 20230707235212.png]]

| Case      | Scenario                                       | 3,3V | 5V  | 12V | GND | Voltage to be measured | Voltage measured | ADC Value |
| --------- | ---------------------------------------------- | ---- | --- | --- | --- | ---------------------- | ---------------- | --------- |
| 1         | undocked, idle                                 | x    | -   | -   | -   | 3,3V                   | 3,3              | 3405      |
| 2         | docked, hdd power off                          | x    | -   | -   | x   | 0,3V                   | 0,76             | 982       |
| 2 no 5v   | docked, no gnd connection at 5v                | x    |     |     |     | 0,76V (derived)        |                  |           |
| 2 no 12v  | docked, no gnd connection at 12v               | x    |     |     |     | 0,74V (derived)        |                  |           |
| 2 neither | docked, no gnd connection at neither 5 nor 12v | x    |     |     |     | 0,84V (derived)        |                  |           |
| 3         | docked, only 5V present                        | x    | x   | -   | x   | 1,32V                  | 1,57             | 1901      |
| 4         | docked, only 12V present                       | x    | -   | x   | x   | 1,98V                  | 2,3              | 2801      |
| 5         | docked, both rails present                     | x    | x   | x   | x   | 2,64V                  | 2,68             | 3193      |

## Calculation of the resistor values

### Derivation of the equations
The image below shows the idea with case 3 (docked, 5v present, 12v not present)
- Vcase3 = 1,32V
- 3,3V is about 2V more than this, which can be modelled as a stacked voltage source over the measuring node
![[Pasted image 20230708001126.png]]

### Calculation using sympy 
```python
from sympy import symbols, Eq, solve

r1 = symbols('r1')
r2 = symbols('r2')
r3 = symbols('r3')
r4 = symbols('r4')

c1_vol = 3.3
c2_vol = 0.3
c3_vol = 1.32
c4_vol = 1.98
c5_vol = 2.64

c1 = Eq(r1, 10e4)
c2 = Eq(3.3/c2_vol, (1/(1/r2 + 1/r3 + 1/r4)) )
c3 = Eq(c3_vol, 1/(1/r3 + 1/r4) * ((3.3-c3_vol)/r1 + (5-c3_vol)/r2 ) )
c4 = Eq(c4_vol, 1/(1/r2 + 1/r4) * ((3.3-c4_vol)/r1 + (12-c4_vol)/r3 ))
c5 = Eq(c5_vol, r4 * ( (3.3-c5_vol)/r1 + (5-c5_vol)/r2 + (12-c5_vol)/r3 ))

c2_vol_fault_none = symbols('c2_vol_fault_none')
c2_fault_none = Eq(c2_vol_fault_none/3.3, (r4/(r1+r4)) )

c2_vol_fault_no5v = symbols('c2_vol_fault_no5v')
c2_fault_no5v = Eq(c2_vol_fault_no5v/3.3, (1/ (1/r4 + 1/r3) ) / ((1/ (1/r4 + 1/r3) ) + r1) )

c2_vol_fault_no12v = symbols('c2_vol_fault_no12v')
c2_fault_no12v = Eq(c2_vol_fault_no12v/3.3, (1/ (1/r4 + 1/r2) ) / ((1/ (1/r4 + 1/r2) ) + r1) )

syms = [
    r1,
    r2,
    r3,
    r4,
    c2_vol_fault_none,
    c2_vol_fault_no5v,
    c2_vol_fault_no12v
]

equations = [
    c2,
    c3,
    c4,
    c5,
    c2_fault_none,
    c2_fault_no5v,
    c2_fault_no12v
]

results = solve(equations, syms)[0]
print(results)
```
### Results

| resistor in calculation | resistor in schematic | Voltage Rail | sympy output | multiplied by 200 | closest e92 value |
| ----------------------- | --------------------- | ------------ | ------------ | ----------------- | ----------------- |
| r1                      | R28                   | 3,3V         | 44,00        | 8800              | 8,87k             |
| r2                      | R22                   | 5V           | 66,67        | 13334             | 13,3k             |
| r3                      | R26                   | 12V          | 80,00        | 16000             | 15,8k             |
| r4                      | R23                   | GND          | 15,77        | 3154              | 3,16k             |

## Dimensioning without the 3,3V Pullup (deprecated)
this is the original calcultion. But since we cannot get a defined value using a digital input pin with an internal pullup when we need to sense for a 10k pulldown, I decided we need to go analog from the start and patch the external pullup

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