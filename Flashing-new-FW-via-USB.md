# Overview
This method uses the STM32-microcontrollers' built-in bootloader already burned into the memory from the factory by STmicroelectronics. It is located in the non-erasable section of the memory so it cannot removed, but it also doesn't use application memory space. 

When entering the STM-bootloader, it initializes some of the peripherals into use and through those old firmware can be read out or new firmware written in. In our use case we take advantage of the USB initialization into DFU-mode (Device Firmware Upgrade). To enter STM's-bootloader you need to be able to open a COM port connection to the BMS via a terminal software and then send "**$B**" to give the command to exit the user application and enter the STM-bootloader.

a Short guide to the procedure can be found here: https://fishpepper.de/2016/09/02/using-dfu-to-flash-stm32-f2-f3-f4-flight-controller-on-windows-and-linux/  , but I'll be breaking down it further into simple chunks for reference sake.

## Software needed
**DFU-util** from http://dfu-util.sourceforge.net/ (command line utility that uses the DFU-standard)
(Windows users) **Zadig** from https://zadig.akeo.ie/ (used to change the USB-driver of the BMS in DFU mode to one that the dfu-util can use)
