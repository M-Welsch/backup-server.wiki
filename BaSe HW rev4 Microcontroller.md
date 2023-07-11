[[BaSe Hardware rev4]]

# Must Have
- available
- USB support (probably used as hid or virtual serial port)
- 12 GPIOs
- 1ADC
- 2 PWM Channels
- RTC or a 16 bit Timer that isn't occupied by the PWM

## Nice to have
- internal RTC


## Peripherials (GPIOs, ADCs ...)
- 6 GPIOs for Display (they go to the hmi board and should share pins with SPI or I²C for future extensions)
- 2 GPIOs for Buttons
- 2 PWM output channels for LED and Display brighness
- 1 ADC for 12V input voltage measurement
- 2 GPIOs for hdd-side 5V and 12V presence regocnition
- 1 GPIO for 5V enable
- 1 GPIO for 12V switch

Power Backup: Future
- 1 GPIO for Enable
- 1 GPIO for some status interrupt

Total (excluding the future options):
- 12 GPIOs
- 2 PWM channels
- 1 ADC

## List
current thinking: 
- the [[BaSe HW rev4 Microcontroller#^stm32f0|STM32]] has the better feature set.
- the atmega might be a lower hanging fruit because I programmed a lot of avrs before
	- might turn out to be false

### AtMega32U2
^atmega32u2
https://www.digikey.de/de/products/detail/microchip-technology/ATMEGA32U2-MUR/2238240
- ~70k in QFN package available on digikey [[2022-12-10]]
- [[DebugWire]] OCD capability
	- probably works with [[DebugWire Adapter Eigenbauloesung]] ^[https://github.com/felias-fogg/dw-link/blob/master/docs/manual.md]
	- works with https://eu.mouser.com/ProductDetail/Microchip-Technology-Atmel/PG164100?qs=w%2Fv1CP2dgqoaLDDBjfzhMQ%3D%3D (50€)
- [[avr-gcc]] works for that^[https://www.microchip.com/wwwproducts/DevTool/digikey/ATmega32U2]

### STM MCU from the [[STM Microcontrollers#^32F0Series|STM32F0*]] series
^stm32f0
![[mcu_STM32F070RBT6]]

### Another (cheaper) [[STM Microcontrollers#^32F0Series|STM32F0*]]-Microcontroller
- basicaller a smaller brother of the upper one ([[mcu_STM32F070RBT6]])
- https://www.digikey.de/de/products/detail/stmicroelectronics/STM32F070F6P6TR/7313047
- Evalboard: https://www.digikey.de/de/products/detail/stmicroelectronics/STM32F072B-DISCO/4502081
- >2kU available on digikey
- ChibiOS has support ^[https://github.com/ChibiOS/ChibiOS/tree/master/os/hal/boards/ST_STM32F072B_DISCOVERY]
- 

# Log

## USB Serial Connection
see also: [[Base HW rev4 USB Connection]]
This basically decides on whether to use [[ChibiOS]] or not. ChibiOS has a USB-Serial Module^[http://chibiforge.org/doc/21.11/hal/group___s_e_r_i_a_l___u_s_b.html], hat might just work.
Downloaded [ChibiStudio](https://sourceforge.net/projects/chibios/) and ran it in `/home/chibios/Projects/ChibiStudio`. I used this path because it seemed to be hardcoded somewhere, didn't take the time to debug.
In `halconf.h` we have a flag that says 
```c
/*
* @brief Enables the SERIAL over USB subsystem.
*/
#if !defined(HAL_USE_SERIAL_USB) || defined(__DOXYGEN__)
#define HAL_USE_SERIAL_USB FALSE
#endif
```

Copied the demo project for the evalboard. It didn't compile, had to adjust the chibiOS path in the Makefile^[https://www.youtube.com/watch?v=_BphAbLPrIM]
```makefile
# Imported source files and paths.
CHIBIOS := ../../chibios_stable-21.11.x
```

copied the demo from https://github.com/ChibiOS/ChibiOS/tree/master/demos/STM32/RT-STM32F070RB-NUCLEO64 to `/home/max/Workspaces/clion/BaSe_PCU_firstTry` and opened its Makefile in clion. Make and [[openocd]] just worked out of the box including on chip debugging!

Then: added USB connections according to [[STM32F070RBT6 USB#Hardware]]. 
![[Pasted image 20230327195024.png]]

![[Pasted image 20230319230205.png]]
Needed some fiddling with the clocks and some other config, but finally the pc recognized it as an USB device: 
based on: /home/chibios/Projects/ChibiStudio/chibios_stable-21.11.x/demos/STM32/RT-STM32F103-STM3210E_EVAL-FATFS-USB/
```
26480cb (HEAD -> main) usb serial driver is properly recognized
```

### Clock Source
needs HSI as clock source:
![[Pasted image 20230609232754.png]]
with this `mcuconf.h`
```c
/*  
* HAL driver system settings.  
*/  
#define STM32_NO_INIT FALSE  
#define STM32_PVD_ENABLE FALSE  
#define STM32_PLS STM32_PLS_LEV0  
#define STM32_HSI_ENABLED TRUE  
#define STM32_HSI14_ENABLED TRUE  
#define STM32_LSI_ENABLED TRUE  
#define STM32_HSE_ENABLED FALSE  
#define STM32_LSE_ENABLED FALSE  
#define STM32_SW STM32_SW_PLL  
#define STM32_PLLSRC STM32_PLLSRC_HSI  
#define STM32_PREDIV_VALUE 1  
#define STM32_PLLMUL_VALUE 6  
#define STM32_HPRE STM32_HPRE_DIV1  
#define STM32_PPRE STM32_PPRE_DIV1  
#define STM32_MCOSEL STM32_MCOSEL_NOCLOCK  
#define STM32_MCOPRE STM32_MCOPRE_DIV1  
#define STM32_PLLNODIV STM32_PLLNODIV_DIV2  
#define STM32_USBSW STM32_USBSW_PCLK  
#define STM32_CECSW STM32_CECSW_HSI  
#define STM32_I2C1SW STM32_I2C1SW_HSI  
#define STM32_USART1SW STM32_USART1SW_PCLK  
#define STM32_RTCSEL STM32_RTCSEL_LSI
```

currently reading over serial doesn't work. Have a look at [[ChibiOS Streams]]
- [x] make serial read work 🔼 ⏳ 2023-03-21 ✅ 2023-07-06