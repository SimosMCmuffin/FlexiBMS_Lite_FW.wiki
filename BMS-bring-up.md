WIP




















Here's a guide how to get started when you get your BMS.

1. Connect the BMS to your PC, sort out your USB-drivers, the Serial Terminal -software you want to use and verify that the BMS get's recognized on the PC ( [Serial-Terminal-Setup-guide](https://github.com/SimosMCmuffin/FlexiBMS_Lite_FW/wiki/Serial-Terminal-Setup-guide) ). This would be also a good time to update the firmware, but you can also do that later ( [Flashing-new-FW-via-USB](https://github.com/SimosMCmuffin/FlexiBMS_Lite_FW/wiki/Flashing-new-FW-via-USB) ).

2. Disconnect the BMS from the PC, wire up your battery pack terminal connections, check that you have correct polarity and plug in the pack (just the terminals). You should see the status LED on the BMS cycle through following pattern Green->Red->Blue->Yellow->Magenta->Cyan->White indicating that the MCU has booted up and is running.

3. After successfully powering up the BMS by connecting the pack terminals, you can then wire up and connect the cell sense&balance wires/connector ( [Battery-wiring-guide](https://github.com/SimosMCmuffin/FlexiBMS_Lite_FW/wiki/Battery-wiring-guide) )

4. Now would be a good time to connect the BMS back to the PC with the USB and check that the BMS is seeing sensible values from the pack, configure the parameters how you want to run your pack and enter the calibration values on the ESD bag that the BMS arrived in.