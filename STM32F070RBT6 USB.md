[[mcu_STM32F070RBT6]], [[usb]] #USB 

# Hardware
wire to these pins^[[[mcu_STM32F070RBT6.pdf]], page 28]
![[Pasted image 20230318165007.png]]
- ESD, EMI see [[an4879-usb-hardware-and-pcb-guidelines-using-stm32-mcus-stmicroelectronics.pdf]], page 6
- VBUS sensing required: "Pin PA9, a five V-tolerant pin, is natively dedicated to VBUS sensing.", see [[an4879-usb-hardware-and-pcb-guidelines-using-stm32-mcus-stmicroelectronics.pdf#page=9]]
- more in [[rm0360-stm32f030x4x6x8xc-and-stm32f070x6xb-advanced-armbased-32bit-mcus-stmicroelectronics.pdf#page=677]]

# Software
## Examples
- with [[ChibiOS]]
	- https://github.com/ChibiOS/ChibiOS/tree/master/demos/STM32/RT-STM32F103-STM3210E_EVAL-FATFS-USB
	- https://github.com/ChibiOS/ChibiOS/tree/master/demos/STM32/RT-STM32WB55CG-NUCLEO48_USB
	- Serial Driver https://www.playembedded.org/blog/stm32-usart-chibios-serial/ and https://www.playembedded.org/blog/vcp-stm32-chibios/
- without ChibiOS
	- ...nothing so far

## Clock
- clock see [[an4879-usb-hardware-and-pcb-guidelines-using-stm32-mcus-stmicroelectronics.pdf]], ch 2.4, page 8
	- needs 48 MHz
		- either internal PLL => must be HSE
			- on [[stm nucleo 32f070]] we have a 8 MHz Crystal
			- just take the 8 MHz and multiply by 6 with PLL?
		- ~~or internal 48MHz Osc? Sync from~~ [[rm0360-stm32f030x4x6x8xc-and-stm32f070x6xb-advanced-armbased-32bit-mcus-stmicroelectronics.pdf#page=89]] states only PLL for USB periperial 
			- USB data stream itself (only for devices with crystal-less USB 2.0 FS interface)
			- internal 48Mhz trimmed on LSE (not good enough for host - but good enough for client?!)
			- ~~MSI and LSE (only STM32L47x/L48x devices). We have STM32F0xxx~~
![[Pasted image 20230319221524.png|600]]

# Caution
ChibiOS (or the respecitve thread) seems to freeze in some way, when the PC doesn't pick up the data. I had a program that periodically sends out a string and toggles a LED. When I deactivate the terminal program on my pc (cutecom in my case), the LED stopped toggling after some time.

problem is not reproducible