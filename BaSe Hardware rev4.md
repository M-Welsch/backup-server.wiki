[[BaSe Hardware]]

# Why a new hardware revision?
Weaknesses of [[Base Hardware rev3b]]:
- needs [[bananapi]] M1
	- supply
	- sata
- The AtTiny816 comes with a series of problems
	- supply situation is really bad now
	- no free debug possibility
	- free compiler allows no optimizations
- [[SATA_Federkontaktverbindung.pdf|Connection over pistons]] has problems
	- no impedance matching
	- SATA connection is impossible on 1 of 3 BaSe
- stepper seems overkill (expensive, big, needs [[stepper_driver_A4988|dedicated driver circuit]]) 
- some more mechanical [[BaSe HW rev3b Mechanik Bugs]]

# Development Documentation
- [[BaSe HW rev4 Tasks]]
- [[BaSe HW rev4 PCB Arrangement]]
	- [[BaSe PWR V4_0]]
- [[BaSe HW rev4 PCB Layer stack]]
- [[BaSe HW rev4 Microcontroller]]
- [[BaSe HW rev4 Power concept]]
- [[Base HW rev4 USB Connection]]
- [[Base HW rev4 Docking Mechanism]]
- [[BaSe HW rev4 Bringup]]
	- [[BaSe HW rev4 Bugs]]
- [[BaSe HW rev4 Power Backup]]