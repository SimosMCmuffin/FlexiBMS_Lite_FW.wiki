This page describes the 3 different power-states currently implemented (FW 0.19) in the MCU, when they are used and what they do.


## Active mode w/ USB
This is otherwise identical to normal active mode, but the MCU's internal 48MHz high-speed oscillator is turned on for USB-communication, so in terms of pure quiescent current pull from the battery, this is the highest power mode.


## Active mode
This power mode is entered from the low-power mode (and also when the BMS is powered on) when either the Opto-isolator input is activated, there is a charger connected, or if configured with $40=1 (CAN-wake up) then a detected activity on the CAN-bus can also change the power mode.

The BMS stays in this power mode until the configured time with $31 (stayActiveTime) has passed, after which it'll switch it's power state to the low-power mode. The stayActiveTime-timer gets reset with a detected USB-connection, charger or activated Opto-input and will stay reset until all of those flags disappear. CAN-bus activity can also reset it, when $40 (CAN-wake up) is enabled (=1), but only when waking up from low-power mode.

CAN-communication can also be used to keep the BMS in active mode by using parameter $39 (canRxRefreshActive). The parameter can be used to extend the stayActiveTime-timer up to a configured amount with the $39-parameter. More specific info can be read on this [HERE](https://github.com/SimosMCmuffin/FlexiBMS_Lite_FW/wiki/$-Parameter-detailed-descriptions).

### Note on the 5V switch-mode regulator and CAN-communication
Normally the 5V switch-mode regulator **(which also powers the CAN-tranceiver)** on the BMS will only be enabled when a charger is connected or the Opto-input is activated, but not with USB-connection. Now in some cases this can cause a problem with CAN-communication with Metr for example, because the 5V regulator stays powered off, even though the stayActiveTime hasn't passed yet. In this case, parameter $38 (duringStandby5vOn) can be set to 1, so the 5V regulator still stays on, even if the other activation flags aren't up, so that the CAN-tranceiver can still communicate with connected devices, but note that this increases the quiescent current draw from the battery pack.

## Low-power mode
This is the currently implemented lowest power mode for the BMS, in which the quiescent current draw from the battery should be <=100µA. Meaning that in a 24 hour period, the BMS should draw less than 2.4mAh of capacity. This makes it suitable for long term storage, but if you know you're shelving a battery pack for a long time (>2 year), then I would at that point recommend disconnecting the BMS completely in any case.

In this power mode the MCU is downclocked from 16MHz to 100kHz. Any unneeded peripherals are turned off, voltage dividers shut-off and switch-mode regulators powered down. The MCU will check for activation signals every couple seconds, like an USB-connection (if there is a 5V present in the USB-connector, indicating a connected up-stream device), the Opto-isolator input is activated, or a charger is connected. In which case it will jump back into active state and reset the stayActiveTime-timer.