[[BaSe Hardware rev4]]

```mermaid
graph LR

Grid-->|230VAC|gridpsu[offboard PSU 12VDC]-->|12VDC|12vin

subgraph BaSe PWR V4.0

12vin[EMI/Protection]-->|12VDC|buck[12V / 5V Buck]

buck-->|130mA|ldo[LDO 5V / 3.3V]

ldo-->|120mA|mcu[MCU]

12vin-->|1,3A|stepperdriver[Stepper Driver]

end

buck-->|1,3A|hdd5v

buck-->|210mA|display

12vin-->|1,78A|hdd12v

stepperdriver[Stepper Driver]-->stepper

buck-->|1,28A|5vin

  

subgraph HDD

hdd12v[12V Supply Rail]

hdd5v[5V Supply Rail]

end

  

subgraph Stepper

stepper[Phases]

end

  

subgraph Single Board Computer

5vin[5V Power Input]

end

  

subgraph BaSe HMI V1.1

display

end
```
## offboard PSU
[[Pasted image 20221211211408.png]]

... like this
- 230VAC -> 12VDC
- Imax > 3,13A (see [[BaSe HW rev4 Power concept#^292b44]])

## 5V Buck
- Vin = 12VDC capable
- Iout > 2,92A (see [[BaSe HW rev4 Power concept#^fa5e81]])
- 5V variant of [[smps_buck_lm2596]]?
	- Pro:
		- well available 
		- cheap (3€ per piece)
		- datasheet has application example for 12V->5V buck
	- Contra: 
		- might not be the most efficient variant
	- take this one! The disadvantages are not too bad


## Consumers at 12V rail
^292b44
- HDD 12V Rail (1,78A[^1])
- Stepper Driver (1,3A)
- 12V->5V Buck converter (1,35A [[BaSe HW rev4 Power concept#^fa5e81]])
please mind that the HDD and the stepper will never be active at the same time!

Total current draw @ 12V: $$I_{BaSeTotal} = 1,78A + 1,35A = 3,13A$$

## Consumers at 5V rail
^fa5e81
- Single Board Computer: 1,28A^[[[Raspberry Pi 4 Current consumption]]]
- Display Backlight: 210mA
- 5V->3,3V LDO
	- MCU (120mA max)
- HDD 5V Rail (1,3A[^1])
$$Iout > \Sigma{Consumers} = I_{SingleBoardComputer} + I_{Display Backlight} + I_{MicrocontrollerAndLdo} + I_{HDD5VRail} = 1,28A + 0,21A + 0,13A + 1,3A = 2,92A$$
$$Iin = Iout * \frac {Voutbuck}{Vinbuck} * \frac 1 {\eta} = 2,92A * \frac 5 {12} * \frac 1 {90\%} = 1,35A$$

# Bringup
see: [[BaSe HW rev4 Bringup#5V SMPS]]

[^1]: [[HDD current consumption]]