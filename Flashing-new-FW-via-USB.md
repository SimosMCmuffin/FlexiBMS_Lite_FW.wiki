# Overview
This method uses the STM32-microcontrollers' built-in bootloader already burned into the memory from the factory by STmicroelectronics. It is located in the non-erasable section of the memory so it cannot removed, but it also doesn't use application memory space. 

When entering the STM-bootloader, it initializes some of the peripherals into use and through those old firmware can be read out or new firmware written in. In our use case we take advantage of the USB initialization into DFU-mode (Device Firmware Upgrade). To enter STM's-bootloader you need to be able to open a COM port connection to the BMS via a terminal software and then send "**$B**" to give the command to exit the user application and enter the STM-bootloader.

a Short guide to the procedure can be found here (also how to use in Linux): https://fishpepper.de/2016/09/02/using-dfu-to-flash-stm32-f2-f3-f4-flight-controller-on-windows-and-linux/  , but I'll be breaking down it further into simple chunks for reference sake.

## Software needed
**DFU-util** from http://dfu-util.sourceforge.net/ (command line utility that uses the DFU-standard)

(Windows users) **Zadig** from https://zadig.akeo.ie/ (used to change the USB-driver of the BMS in DFU mode to one that the dfu-util can use)

## Windows guide
**_I recommend disconnecting the battery pack and charger_ from the BMS and then connecting it to the PC with only the USB in the case of flashing new FW. I also recommend either copy-pasting your old settings from the terminal for backup or at least taking a screenshot of them**

Open up you terminal software and connect to the BMS' COM port.

![](https://esk8-news-objects.s3.dualstack.us-east-1.amazonaws.com/uploads/original/3X/1/4/14ccc97edfee3d6b8619cdf432c6cb4e56d05b8e.png)

Check that you're connected with "$?", which should print the command menu. Send "$B" to command the BMS to enter the STM-bootloader, the COM port connection should then close and a new USB device be recognized as "STM Device in DFU Mode". If you have already installed the correct USB-drivers the BMS should appear as "STM32 BOOTLOADER" then you can skip the next section.

### (Windows) Installing correct USB driver for the DFU mode
Once you have entered the BMS into the DFU mode it should first disconnect the COM port and shortly reappear as "STM Device in DFU Mode".
![](https://esk8-news-objects.s3.dualstack.us-east-1.amazonaws.com/uploads/original/3X/0/5/0590177b5eecee274c62918d672df5bdf4ef7a38.png)
![](https://esk8-news-objects.s3.dualstack.us-east-1.amazonaws.com/uploads/original/3X/0/6/0649cef6934a2932544ec63d3595c647e62593d1.png) 

At this point you need to change the USB original driver with Zadig for the "STM Device in DFU Mode"/"STM32 BOOTLOADER" to a "WinUSB" one.
![](https://esk8-news-objects.s3.dualstack.us-east-1.amazonaws.com/uploads/original/3X/6/2/620f92e166939401a8ba7e27e731c792485bbe17.png)

The device should then appear as "STM32 BOOTLOADER" in the device manager. done.

![](https://esk8-news-objects.s3.dualstack.us-east-1.amazonaws.com/uploads/original/3X/d/7/d73385d8ec95d66caed5c5b158789270f315b268.png)

### Flashing new firmware
First get your new firmware image file either from the githubs release page or the "Binaries" folder found in the root directory. Download the .bin-file of the wanted FW-version. I recommend putting it in the same folder as you have extracted the DFU-util into.

![](https://esk8-news-objects.s3.dualstack.us-east-1.amazonaws.com/uploads/original/3X/4/e/4e63f85b5548bfd5f1f9ece3b4b418f67a22ef40.png)

Open your command line interface by holding SHIFT and RIGHT-CLICKing in the folder and selecting "Open command window here", this automatically sets the working directory to the folder where you open the command line from.

![](https://esk8-news-objects.s3.dualstack.us-east-1.amazonaws.com/uploads/original/3X/8/d/8d2a89f93c460ac856c539c1589a738ed6cac892.png)

Try entering command "dfu-util -l", this will list any DFU devices found on the PC. IF you have the correct drivers installed that work with the DFU-util then it should list the devices found and otherwise it will complain that it cannot open the found DFU device(s).

![](https://esk8-news-objects.s3.dualstack.us-east-1.amazonaws.com/uploads/original/3X/a/2/a2d95fbc8727da4e6ab1f977c2f36d51ce31c762.png)

