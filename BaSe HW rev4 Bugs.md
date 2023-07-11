[[BaSe Hardware rev4]]

This is a collection of hardware bugs on the first batch of hw rev4 boards (... enumerate ... tbd)

# BaSe PWR V4.0

## USB doesn't have an ESD protection diode
needs one ...

## Fuse is not in a holder
use fuse-holder in next revision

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

# Overvoltage Protection doesn't work
The fuse would blow at about 5A. The TVS Diode [[diode_tvs_824501121]] draws this current at 16,11V, which is too much, see [[diode_tvs_we_824501121_measurement.pdf]]