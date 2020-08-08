Note. For the status LED to be able to light up a battery pack needs to be connected at least to the terminal connectors, as the status LED gets it power from the pack side.

| Color  | Description |
| --- | --- |
| Blue | 5V detected from USB-connector and USB is initialized |
| Green | Charging is starting or is in progress (current is flowing from charger to the battery) |
| Yellow | BMS is balancing (can happen along side charging) or storage discharging |
| Red | BMS in fault state during charging and charging has been paused, charging will be reattempted to restart after refreshWaitTime ($18) has passed |