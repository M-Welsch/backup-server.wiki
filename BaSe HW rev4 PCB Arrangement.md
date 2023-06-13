[[BaSe Hardware rev4]]

![[BaSe HW rev4 PCB Arrangement 2023-03-23 12.43.04.excalidraw]]


# Distribution of functions to the PCBs
Constraints:
- Power comes from our Power supply and is distributed from there, see [[BaSe HW rev4 Power concept]]

## Options

### Option 1: Have everything on the carriage
Advantages:
- A single string of cables would go from SBC to the carriage

Disadvantages:
- All cables would move since carriage PCB would be the star point
![[Pasted image 20230323151759.png|1000]]

### Option 2: Have everything on the HMI
Advantages:
- less moving cables (only USB3.0, Power and Sense signals)
- smaller carriage possible

Disadvantages:
- we have a loop between USB 3.0, Power SBC and Power USB Adapters -> bad for EMC

![[Pasted image 20230323152159.png|1000]]

### Option 3: Have the "PCB" tied to the SBC
Advantages:
- small ground loops

Disadvantages:
- we need to stick with one kind of SBC to make this work. 

Hint: Option 2 would be this with more flexibility regarding the SBC
![[Pasted image 20230323162529.png]]

# Conclusion
as of now [[#Option 1: Have everything on the carriage]] is the best because
- best EMC concept
- most flexibility for the HMI board (can even be the old [[BaSe_HMI_V1_1]] with an ZIF adapter)