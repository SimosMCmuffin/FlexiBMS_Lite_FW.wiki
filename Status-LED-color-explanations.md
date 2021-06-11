Note. For the status LED to be able to light up a battery pack needs to be connected to the pack terminal connection, as the status LED gets it power from the pack.
# 0.18

| Color  | Description |
| --- | --- |
| Blue solid | 5V detected from USB-connector and USB is initialized |
| Green solid | Charging is starting or is in progress (current is flowing from charger to the battery) |
| Green blink | Charging is starting or is in progress (current is flowing from charger to the battery) |
| Yellow solid | BMS is balancing (can happen along side charging) or storage discharging |
| Red solid | BMS in fault state during charging and charging has been paused, charging will be reattempted to restart after refreshWaitTime ($18) has passed |
| Magenta/purple solid | BMS has logged fault flags, clear flags to remove indication |

# <0.18
| Color  | Description |
| --- | --- |
| Blue | 5V detected from USB-connector and USB is initialized |
| Green | Charging is starting or is in progress (current is flowing from charger to the battery) |
| Yellow | BMS is balancing (can happen along side charging) or storage discharging |
| Red | BMS in fault state during charging and charging has been paused, charging will be reattempted to restart after refreshWaitTime ($18) has passed |