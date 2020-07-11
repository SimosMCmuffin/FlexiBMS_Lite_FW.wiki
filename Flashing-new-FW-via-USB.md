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

At this point you need to change the USB original driver with Zadig for the "STM Device in DFU Mode"/"STM32 BOOTLOADER" to a "WinUSB" one. Go to Options->"List all devices" to list all the USB devices.

![](https://esk8-news-objects.s3.dualstack.us-east-1.amazonaws.com/uploads/original/3X/5/5/5514a7fa0c3599631229639ac498c2417b5a56ab.png)
![](https://esk8-news-objects.s3.dualstack.us-east-1.amazonaws.com/uploads/original/3X/6/2/620f92e166939401a8ba7e27e731c792485bbe17.png)

The device should then appear as "STM32 BOOTLOADER" in the device manager. done.

![](https://esk8-news-objects.s3.dualstack.us-east-1.amazonaws.com/uploads/original/3X/d/7/d73385d8ec95d66caed5c5b158789270f315b268.png)

### Flashing new firmware
First get your new firmware image file either from the github's release page or the "Binaries" folder found in the root directory. Download the .bin-file of the wanted FW-version. I recommend putting it in the same folder as you have extracted the DFU-util into.

![](https://esk8-news-objects.s3.dualstack.us-east-1.amazonaws.com/uploads/original/3X/4/e/4e63f85b5548bfd5f1f9ece3b4b418f67a22ef40.png)

Open your command line interface by holding SHIFT and RIGHT-CLICKing in the folder and selecting "Open command window here", this automatically sets the working directory to the folder where you open the command line from. (WIN10 v1709 or newer) go to the DFU-util folder and then click on the folder's address path and type "CMD" to open the command line interface set in the directory.

![](https://esk8-news-objects.s3.dualstack.us-east-1.amazonaws.com/uploads/original/3X/8/d/8d2a89f93c460ac856c539c1589a738ed6cac892.png)

Try entering command "dfu-util -l", this will list any DFU devices found on the PC. IF you have the correct drivers installed that work with the DFU-util then it should list the devices found and otherwise it will complain that it cannot open the found DFU device(s).

![](https://esk8-news-objects.s3.dualstack.us-east-1.amazonaws.com/uploads/original/3X/a/2/a2d95fbc8727da4e6ab1f977c2f36d51ce31c762.png)

Note what the alt-number is for the "Internal Flash", this will be used for the flashing command.

![](https://esk8-news-objects.s3.dualstack.us-east-1.amazonaws.com/uploads/original/3X/d/f/df4899ec1583da3d9810156de6182acf40431455.png)

Now is time to give the flashing command and tell what device to flash, what memory address and what file.

Basic command would be “dfu-util.exe -a 0 -s 0x08000000:leave -D BINARYNAME.bin”. Meaning device at alt=0, starting memory address 0x08000000 and leave DFU-mode after flashing, binary (.bin) image file name XxXxXxXx.bin .

The flashing process will start and will likely fail couple times with a message shown below. There is a bug in the STM-bootloader that causes the DFU commands to sometimes or even often to fail.
![](https://esk8-news-objects.s3.dualstack.us-east-1.amazonaws.com/uploads/original/3X/d/3/d30b5aa765561dcbe4da7e59b00f03b06d881cf7.png)

Now it's important that you keep retrying the flashing command until the new image gets successfully flashed, otherwise you'll be left with a corrupted FW and now you need to use a hardware programmer to flash a clean FW into the MCU, because you can't enter into the DFU-mode through the terminal anymore.

I succeeded luckily on the 2nd attempt.
![](https://esk8-news-objects.s3.dualstack.us-east-1.amazonaws.com/uploads/original/3X/5/2/527738784eed341de3afe048d3372d0ab1288b5e.png)

After the flashing finishes successfully, the BMS will exit DFU mode and boot into user application. Check through the terminal that the FW has upgraded and I recommend loading the default parameter values and then using your backed up ones to rewrite the old values back and save them to the Flash memory. This method can also be used to downgrade the FW to an earlier version, by simply selecting an older binary image file in the DFU-util.