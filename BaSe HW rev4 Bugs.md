[[BaSe Hardware rev4]]

This is a collection of hardware bugs on the first batch of hw rev4 boards (... enumerate ... tbd)

# BaSe PWR V4.0

## USB doesn't have an ESD protection diode
needs one ...

## Fuse is not in a holder
use fuse-holder in next revision

## G2-Q5 have the wrong footprint
on pcb: SOT-323-SC-70
real: SOT 23-3
similar but wrong enough to really suck 

## Overvoltage Protection doesn't work
The fuse would blow at about 5A. The TVS Diode [[diode_tvs_824501121]] draws this current at 16,11V, which is too much, see [[diode_tvs_we_824501121_measurement.pdf]]
# BaSe USB Adapter Carriage V1.0
## USB C Plug is hard to mount
- Pins were bent during mounting
please use another one next time or hire a pro

# BaSe USB Adapter Frame V1.0
## Crossed Lanes on USB3 connection
I crossed Lanes
![[Pasted image 20230608214251.png|500]]

Patch worked
![[Pasted image 20230608215846.png|500]]

![[Pasted image 20230611231042.png]]

## R23 and R26 silkscreen label flipped
![[Pasted image 20230801220731.png]]

## Design doesn't allow for fast docking detection
to see if we have docked, we need to measure an adc value and compare it to some threshold, see [[Base HW rev4 USB Connection#Voltage sensing]]. We shorted a currently unused line (i2c_sda) to GND to enable a fast detection. To the [[BaSe HW rev4 Microcontroller]] it is PB9.
![[Pasted image 20230910210209.png]]