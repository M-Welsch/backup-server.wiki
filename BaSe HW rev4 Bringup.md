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

# Docking and Undocking
it seems that the motor draws significant current at first. Observation is qualitatively reproducible
```
[22:06:45:173] ch> undock␍␊
[22:06:45:867] i=153␊
[22:06:45:877] i=297␊
[22:06:45:888] i=230␊
[22:06:45:898] i=174␊
[22:06:45:908] i=177␊
[22:06:45:918] i=158␊
[22:06:45:938] i=154␊
[22:06:45:948] i=142␊
[22:06:45:958] i=117␊
[22:06:45:968] i=138␊
[22:06:45:979] i=135␊
[22:06:45:989] i=149␊
[22:06:45:999] i=140␊
[22:06:46:009] i=143␊
[22:06:46:019] i=150␊
[22:06:46:029] i=130␊
[22:06:46:039] i=145␊
[22:06:46:049] i=158␊
[22:06:46:059] i=137␊
[22:06:46:070] i=161␊
[22:06:46:080] i=141␊
[22:06:46:090] i=134␊
[22:06:46:100] i=151␊
[22:06:46:110] i=142␊
[22:06:46:120] i=138␊
[22:06:46:130] i=161␊
[22:06:46:140] i=137␊
[22:06:46:150] i=131␊
[22:06:46:161] i=159␊
[22:06:46:171] i=143␊
[22:06:46:181] i=146␊
[22:06:46:191] i=152␊
[22:06:46:201] i=134␊
[22:06:46:211] i=126␊
[22:06:46:221] i=155␊
[22:06:46:231] i=152␊
[22:06:46:241] i=143␊
[22:06:46:252] i=128␊
[22:06:46:262] i=135␊
[22:06:46:272] i=136␊
[22:06:46:282] i=153␊
[22:06:46:292] i=139␊
[22:06:46:302] i=141␊
[22:06:46:312] i=154␊
[22:06:46:322] i=136␊
[22:06:46:332] i=134␊
[22:06:46:342] i=160␊
[22:06:46:353] i=139␊
[22:06:46:363] i=150␊
[22:06:46:373] i=151␊
[22:06:46:383] i=132␊
[22:06:46:393] i=132␊
[22:06:46:403] i=150␊
[22:06:46:413] i=143␊
[22:06:46:423] i=150␊
[22:06:46:433] i=134␊
[22:06:46:444] i=133␊
[22:06:46:454] i=140␊
[22:06:46:464] i=148␊
[22:06:46:474] i=139␊
[22:06:46:484] i=145␊
[22:06:46:494] i=149␊
[22:06:46:504] i=133␊
[22:06:46:514] i=138␊
[22:06:46:524] i=158␊
[22:06:46:535] i=137␊
[22:06:46:545] i=153␊
[22:06:46:555] i=152␊
[22:06:46:565] i=132␊
[22:06:46:575] i=135␊
[22:06:46:585] i=149␊
[22:06:46:595] i=138␊
[22:06:46:605] i=153␊
[22:06:46:615] i=138␊
[22:06:46:626] i=132␊
[22:06:46:636] i=147␊
[22:06:46:646] i=148␊
[22:06:46:656] i=139␊
[22:06:46:666] i=149␊
[22:06:46:676] i=146␊
[22:06:46:686] i=129␊
[22:06:46:696] i=139␊
[22:06:46:706] i=158␊
[22:06:46:717] i=139␊
[22:06:46:727] i=151␊
[22:06:46:737] i=146␊
[22:06:46:747] i=133␊
[22:06:46:757] i=129␊
[22:06:46:767] i=153␊
[22:06:46:777] i=149␊
[22:06:46:787] i=144␊
[22:06:46:797] i=127␊
[22:06:46:808] i=134␊
[22:06:46:818] i=134␊
[22:06:46:828] i=151␊
[22:06:46:838] i=141␊
[22:06:46:848] i=137␊
[22:06:46:858] i=161␊
[22:06:46:868] i=137␊
```

This figure shows the motor current when it just runs without the spindle connected. Just freely. The mean value in steady-state (between 100 and 700) is 141.
The maximum value was 295
There is a spurious current spike that lasts for one sample
![[Pasted image 20230905222334.png]]
The following graph shows a run when I held the clutch until stalling. The maximum value recorded was 341
![[Pasted image 20230905222018.png]]

Stalling in detail looks like that
![[Pasted image 20230905223640.png]]

undocking looks like that. Mean value after the initial peak was 146
![[Pasted image 20230905231339.png]]

docking looks like this
![[Pasted image 20230905232454.png]]

I derive the following
- it can happen that we have spurious current spikes (like at x=800 in [[Pasted image 20230905222334.png|the free-run graph]]). Therefore we need to trigger overcurrent if this happens multiple times
- The nominal current is expected to be higher than 150 (round about)
- Initially it draws very high currents (maximum values of almost 300)
- The maximum recorded and provokable current is 341. Stalling happens at this point
- [ ] docking and undocking "Auswertung" 🔼 🛫 2023-09-06

# Repetitive Docking and Undocking
Testbench:
- base-hil: https://github.com/M-Welsch/base-hil/commit/f1d39273b0fc09deacc42ae89c588cfa8783668f
- base-pcu: https://github.com/M-Welsch/base-pcu/commit/05ffc03b219f01379f8985050b1f9087f52de42a
- using jupyter with `2023-09-07_BaSe_Dauertest.ipynb` located in base-hil

| date           | cycles |
| -------------- | ------ |
| [[2023-09-07]] | 100    |
| [[2023-09-10]] |        |
| [[2023-09-21]] | 90     |
|                |        |

Results:
- 100 cycles went without an issue
- especially undocking is a bit rough. I want to slow the motor down a bit (by pwm)
- we resolved the "roughness" and made some changes to the protocol. Need new HIL software.

## Requirements
Also I defined the actual testcase now:
- repeating for x times
	- dock
	- get current logs
	- get docking state
	- access USB stick
	- tick
	- transfer 1GB of random data
	- tock -> calculate transfer rate
	- undock
	- get current logs
	- get docking state
	- log docking time somehow ...

## Test Setup
using a Kingston USB 3 stick. udev rule: (doesn't work. It creates the symlink, but when mounting it says `mount: /home/max/Desktop/mntdir: /dev/bus/usb/001/051 is not a block device.`)
```udev
SUBSYSTEM=="usb", ATTRS{idVendor}=="0951", ATTRS{idProduct}=="1666", SYMLINK+="BASE_USB_STICK"
```

hardcode to `/dev/sdc1` then. Fstab entry
```
/dev/sdc1 /home/max/Desktop/mntdir ext4 noauto,user,rw
```

create 1GB testfile with `dd if=/dev/urandom of=dummy count=1048576 bs=1024`

## Results
Software:
- base-pcu: https://github.com/M-Welsch/base-pcu/commit/b460f426f15a9b3defbbce6db068972474bfc8d4
- base-hil: https://github.com/M-Welsch/base-hil/commit/33b297fa1b00adc794c29e93a4b2ae8cd2828411

10 iterations at [[2023-09-21]]
![[Pasted image 20230921230359.png]]
70 iterations
![[Pasted image 20230922082148.png]]
# RTC
see application note [[an3371-using-the-hardware-realtime-clock-rtc-in-stm32-f0-f2-f3-f4-and-l1-series-of-mcus-stmicroelectronics.pdf]]
- [x] how do I have to configure RTC_ALRMAR to ring an alarm on a specific date and time? see [[rm0360-stm32f030x4x6x8xc-and-stm32f070x6xb-advanced-armbased-32bit-mcus-stmicroelectronics.pdf#page=513]] ✅ 2023-09-19
- Masks should all be 0
- date corresponds to "day of month" (see [[rm0360-stm32f030x4x6x8xc-and-stm32f070x6xb-advanced-armbased-32bit-mcus-stmicroelectronics.pdf#page=486]])
- have to check for the year manually