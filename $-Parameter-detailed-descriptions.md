## $0 (Battery pack S-count)
This parameter is used to tell the BMS how many series cells (S-count) are in the connected battery pack. If the sensed cell voltages are outside of expected values, then the BMS will go into a fault state and stop the charging to protect the battery. 

If this is set to 0, then cell sensing is not used, meaning that only the voltage sensed at the BMS' battery terminals is used to monitor the battery voltage, in this mode all sensed cell voltages are ignored. This could be used for a lead-acid battery for example.

For example, if you have a 10S pack, but you have accidentally configured the BMS for a 9S ($0=9) pack, then in this case, this would trigger a ("CELL10_VOLT_ERROR"), because cell #10 would be showing a normal cell voltage, when it shouldn't.

Alternatively, if you had a 10S pack, but you have accidentally configured the BMS for a 11S ($0=11) pack, then in this case, this would trigger a ("CELL11_LOW_VOLT"), because cell #11 would be showing a cell voltage below the allowed limit.

In either above described situation, the BMS would not attempt to charge the battery, if a charger is detected, but stay in a fault-state, showing a red LED on the on-board status LED.

## $1 (Maximum charging current)
The maximum allowed charging current allowed to flow to the battery during charging. Current values sensed above this value trigger a fault state (fault name: "HIGH_CHG_CURR") and stop the charging.

Used to protect the battery pack from too high of a charging current. For example, if you only ever want a maximum current of 5.0 Amps used to charge the battery, then you would configure $1 to "5000" (mA). Then if a charger outputs a current higher than 5000 milliAmps, the BMS would stop the charging.

Note. FlexiBMS can't lower the current flow coming from the charger towards the battery. It can only either allow the current to flow or stop it from flowing, but otherwise the actual set current flow is controlled by the charger.

## $2 (Termination current limit)
The minimum allowed charging current allowed to flow to the battery during charging. This value is used to stop the charging at a set current, usually towards the end of charging, when the charging current starts to taper down as the battery voltage approaches the charger's floating voltage, but instead of letting the current drop down to ~0 mA, we can terminate the charging at an earlier current limit, for example, when the current has fallen down to 500 mA (0.5 A) by setting this parameter to "500" (mA).

## $3 (Minimum cell voltage)
This parameter is used to set the lowest allowed cell voltage, any sensed cell voltage below this value trigger a fault state (fault name: "CELLxx_LOW_VOLT", xx = cell number) and stop the charging. This is meant to stop charging of any deeply discharged cells by accident.

By default this is set to "2000" (mV), so if any cell, meant to be connected as configured by $0 (Battery pack S-count), is below 2000 milliVolts (2.0 Volts), then this would trigger the low cell voltage error for those sensed cells and not allow charging.

## $4 (Maximum cell voltage)
This in contrast to $3, is used to set the highest allowed cell voltage, any sensed cell voltage above this value trigger a fault state (fault name: "CELLxx_HIGH_VOLT", xx = cell number) and stop the charging. This is meant to stop charging of any overcharged cells by accident.

By default this is set to "4250" (mV), so if any cell, meant to be connected as configured by $0 (Battery pack S-count), is above 4250 milliVolts (4.25 Volts), then this would trigger the high cell voltage error for those sensed cells and not allow charging.

## $5 (Minimum charger voltage)
Minimum detection voltage for a connected charger. If a voltage is connected to the charger-port, which is below this limit, then the BMS doesn't start to initiate charging procedure. By default this is set to "10000" mV (10.0 Volts), so if the BMS doesn't measure a voltage of at least 10 Volts on the charger-port, it considers that a charger is therefore not connected.

## $6 (Maximum charger voltage)
Maximum voltage for a connected charger. If a charger is connected to the charger-port, which output a voltage above this limit, then the BMS goes into a fault state (fault name: "HIGH_CHG_VOLT"). By default this is set to "55000" mV (55.0 Volts), so if the BMS measures a voltage of above this on the charger-port, it considers that an incorrect charger is connected.

a good rule of thumb for configuring parameters **$5 and $6** is to set the $5, lower limit to 2500 * "Pack S-count" and $6, upper limit to 4250 * "Pack S-count". This is for normal 3,6V/3,7V Lithium chemistries, which roughly live between 3,0V empty to 4,2V full cell voltage wise.

So with the values shown above, with a 10S pack, once the charger-port's voltage rises above 25.0V then the BMS would start to initiate the charging, but if it goes above 42.5V, it would halt the starting of the charging. For example, if you accidentally connected a charger meant for 12S pack (50,4V at full) then the BMS would be able to stop the charging from beginning because the charger is outputting a too high of a voltage for this pack.

## $7 (Minimum pack voltage)
Only used if $0 (Battery pack S-count) is set to 0. Used in place of cell sensing, but otherwise functionally identical to $3, but the sensed pack voltage at the BMS' pack terminal is used.

## $8 (Maximum pack voltage)
Only used if $0 (Battery pack S-count) is set to 0. Used in place of cell sensing, but otherwise functionally identical to $4, but the sensed pack voltage at the BMS' pack terminal is used.

## $9 (Termination cell voltage)
Sets the highest cell voltage allowed during charging after which the charging is stopped. Could be also called "Charging cell end voltage".

By default set to "4180" mV (4.18 Volts), meaning that if any cell voltage during charging goes above this, then the charging is ended **without a fault**.

## $10 (Termination pack voltage)
Only used if $0 (Battery pack S-count) is set to 0. Used in place of cell sensing, but otherwise functionally identical to $9, but the sensed pack voltage at the BMS' pack terminal is used.

## $11 (Cell balance voltage)
Allows cell to be balanced when they are above this set voltage, if they need to be balanced in conjunction with $12.

Can be used to prevent cell balancing from happening at too low voltages, but rather only allow the cells to be balanced once they are above this voltage limit.

## $12 (Cell difference voltage)
The maximum allowed difference between the lowest voltage cell in the pack and the highest voltage cell in the pack. Can be thought of as "how tightly the pack is balanced".

By default set to "10" mV, meaning that if the difference between the lowest and highest voltage cells is greater than this amount, then start balancing the highest cells once they are above the balancing voltage set by $11 and until they are within $12 of the lowest voltage cell.

## $13 (Minimum allowed NTC temperature)
Used only if $13 is configured as something else than "0". If you're using an external NTC-temperature probe, then this sets the lower limit of allowed temperatures for charging. The units are in Kelvin.

Can be used to measure the temperature at the pack itself (if that's where you have positioned the external NTC-probe) to protect it from being charged at too low of a temperature, potentially damaging the cells, which can easily happen at sub-zero temperatures.

## $14 (Maximum allowed NTC temperature)
Used only if $14 is configured as something else than "0". If you're using an external NTC-temperature probe, then this sets the higher limit of allowed temperatures for charging. The units are in Kelvin.

Can be used to measure the temperature at the pack itself (if that's where you have positioned the external NTC-probe) to protect it from being charged at too high of a temperature, potentially damaging the cells.

## $15 (Minimum allowed BMS temperature)
Functionally identical to $13, but uses the temperature sensors available on the BMS itself.

## $16 (Maximum allowed BMS temperature)
Functionally identical to $14, but uses the temperature sensors available on the BMS itself.

## $17 (Always balancing)
This true/false setting is used to allow balancing to happen outside of charging, whereas normally balancing is only allowed then charging is happening or a charger is connected & detected by the BMS. Parameters $11 and $12 still apply.

This can be a useful setting if you're balancing a pack that is heavily unbalanced, but can't leave it hooked up to a charger all day. Or alternatively you're just balancing packs, but not charging them, in which case remember to configure $11 and $12 accordingly to allow balancing to happen, if the cells for example are not at full/top voltages.

## $18 (Fault wait time)
Internally named "refreshWaitTime", but functionally a better name would be "faultWaitTime". This parameter sets the time the BMS wait in the fault-state, if a fault condition occurs, before trying to restart charging. By default "30" seconds.

For example, if during charging, a fault is detected, the BMS will the stop the charging and go into the fault-state (status LED is red), and it will be in the fault-state for the configured time as set with this parameter, before re-checking if the fault-condition has cleared, and if yes, restarts the charging, or if not, hopping back into fault-state to wait the configured time again.

## $19-28 (ADC gain and offset values)
Parameters $19-28 are used to calibrate the conversion results of the MCU's internal Analog Digital Conversions.

There is gain calibration and offset calibration, allowing users who want to fine-tune their analog conversion results to calibrate their BMS' themselves.

I have calibrated the units when I have been shipping them and the calibration values I got are listed on the ESD bag label, in which the BMS units are shipped in. With those values applied, users should get roughly +-1% accuracy for their AD-conversions. [ADC calibration values](https://github.com/SimosMCmuffin/FlexiBMS_Lite_FW/wiki/ADC-Calibration-values)

## $29 (External NTC Beta-value)
This parameter can be used to set the external NTC-probe's Beta-value if it's something different from the default "3380" value. If you are running your own probe, then make sure it's a 10kOhm resistance and you can then configure it's Beta-value into the BMS with this parameter.

## $30 (ADC Oversampling)
This parameter can be used to change the oversampling setting used by the MCU's ADC. By default it's set to 16, meaning that the ADC takes 16 samples and then takes the average of that result. Allowed values: 1;2;4;8;16.

Can be set to lower sampling if wanting to check the true jitter amount in the readings, as oversampling can hide the noise and jitter really present in the measurable signals. After changing the parameter and saving them to the flash, the MCU needs to be reset for the ADC to be initialized with the new oversampling setting.

## $31 (Stay active time)
More info on the different power modes [HERE](https://github.com/SimosMCmuffin/FlexiBMS_Lite_FW/wiki/Power-modes).

This parameter sets the amount of time in hours that the BMS will stay in active mode. Powering up the BMS, a detected charger, activated Opto-input and if $40 (CAN wake-up) is set to 1 and CAN-bus activity is detected in the low-power mode reset the timer back up to the configured time. After the stayActiveTime-timer has lapsed, the BMS switches to low-power mode.

## $32 (keep 5V always On)
Setting this parameter to 1 forces the switch-mode 5V regulator to always be enabled, regardless of power mode or activation signals.

Increases quiescent current draw from battery greatly. Not recommend to be enabled for long term storage.

## $33 (Balancing temperature ratio)
This parameter allows dynamically changing the max amount of active balancing resistors based on the BMS temperature, if set to 0, then the BMS uses a static maximum of 5 resistors allowed to balance at any time.

The way this works, is that first the current BMS temperature is compared to the configured maximum BMS temp ($16) and the difference is then divided by the $33 (balancing temperature ratio) and the resulting integer number is the maximum allowed resistors to be used for balancing at that point. This means that as the measured BMS temperature rises and approaches the maximum allowed BMS temperature, the allowed amount of active balancing resistors goes down, decreasing the extra heat generated on the BMS itself.

For example, current BMS temperature is 300K and max BMS temp is 330K. 330(K) - 300(K) = 30, if set $33 is set to 3 (default), then the maximum allowed active balancing resistors is 30 / 3 = 10. if the $33 was set to 6, then max allowed active balancing resistors is 30 / 6 = 5.

Note. This parameter is only used to calculate the maximum active balancing resistors allowed at any time based on temperature, but if less cells need to be balanced, then in that case this parameter doesn't do anything. In case that there are more cells that need to be balanced than the max allowed active resistors, then the BMS will prioritize the most un-balanced cells first (highest voltage difference, when compared to the lowest voltage cell).

## $34 (Storage cell voltage)
If storage discharging is enabled by setting $35 to something else than 0, then this parameter configures the voltage that the cells will be discharged to when the time configured with $35 (Storage discharge timer) has lapsed.

## $35 (Time to storage discharge)
When this parameter is set to something else than 0, then storage discharging is used. The discharging of the cells to storage voltages will start when the amount of time configured in hours with $35 has lapsed, since the last charging event ended for the battery.

## $36 (CAN-communication LED activity tick)
With this setting enabled, the onboard LED on the BMS will give short **cyan** flashes when the BMS receives CAN-frames successfully, meaning no frame error and correct CAN ID. This can be used to quickly verify that the BMS is receiving CAN-communication successfully.

If the CAN activity tick is enabled, but no cyan flashes are seen (assuming that there is a device sending CAN-frames to the BMS) then it could either mean that the onboard CAN-tranceiver is unpowered, incorrect CAN ID is being used to send frames to the BMS, there is no device sending frames to the BMS or the wiring is wrong (CANH and CANL the wrong way around for example).

Note. That if CAN-communication needs to be received even if a charger is not connected or the Opto-input is activated, then you need to enable parameter $38 (during standby 5V on), because otherwise the switch-mode 5V regulator is off, which powers the CAN-tranceiver on the BMS.

## $37 (CAN ID)
This is the CAN ID the BMS will identify itself as. Needs to be unique. By default "10".

The BMS will discard with it's internal HW filters any  CAN-frames that do not have the correct ID.

If changed, then save parameters to flash with "$S" and reboot the BMS with "$R", so the new CAN ID value is loaded into the HW filters.

## $38 (during standby 5V on)
Enabling this setting will keep the switch-mode 5V regulator on, if the $31 stayActiveTime hasn't lapsed, but no charger is detected or the Opto-input is not active. Whereas, if this setting is disabled, the switch-mode 5V regulator is turned off, if no charger is detected or the Opto-input is not active.

In the case that you want to use CAN-communication, but have problems getting it to work, I recommend enabling this setting, to make sure that the CAN-tranceiver on the BMS will stay powered on.

In comparison to $32 (keep 5V always On), enabling this setting will still allow the BMS to disable the switch-mode 5V regulator when going into the low-power mode.

## $39 (CAN RX refresh active time)
Enabled by setting it to something else than 0. This parameter can be used to keep the BMS in the active mode, by increasing/refreshing the length of the stayActiveTime-timer, so it doesn't go into low-power mode, by receiving CAN-frames.

It's configured as minutes and will refresh the stayActiveTime-timer **UP TO** that time. For example, $39 is set to 10 (minutes), if a CAN-frame is succesfully reached, but the stayActiveTime has 300 minutes still left, then it has no effect, but if the stayActiveTime has for example 5 minutes still left, then the successful CAN-frame reception would refresh it to the configured 10 minutes.

Useful to keep the BMS from going into low-power mode to allow CAN-communication, but not to extend the time to the full $31 (Stay active time) length, so once the CAN-communication stops, the BMS will soon enter low-power mode to save power.

## $40 (CAN wake-up)
Enabling this setting by setting it to 1, allows the BMS to scan the CAN-bus for activity (any bus activity will do this, even if it's not meant for the particular BMS' CAN ID) in low-power mode periodically and if activity is found, then the stayActiveTime-timer is refreshed to the full time as configured via $31 (Stay active time) and it will wake-up the BMS to active mode.

## $41 (Parallel pack count)
**note. still experimental as of FW 0.19**

This parameter is used in the case that you're running multiple battery packs, with their own BMS', connected to the same charger-port. It tells the BMS the amount of parallel packs connected in the setup. 0 means that there are no parallel packs, aka normal standalone operation. 1 would tell the BMS to expect to see 1 parallel pack and so on.

More detailed info on how to configure and run packs in parallel mode is described [HERE](https://github.com/SimosMCmuffin/FlexiBMS_Lite_FW/wiki/Parallel-pack-configuration-and-operation).

## $42 (Current voltage ratio)
**note. still experimental as of FW 0.19**

This is used in parallel pack operation mode ($41 is not 0) and is used to compensate pack voltages based on the charging current.

More detailed info on how to configure and run packs in parallel mode is described [HERE](https://github.com/SimosMCmuffin/FlexiBMS_Lite_FW/wiki/Parallel-pack-configuration-and-operation).

## $43 (Restart charging time)
This parameter sets in seconds, the time to wait after a **successful** ending of charging (not fault-based stop) to restarting charging again.

There are a few use cases where one could want to restart charging automatically after a set time. 

For example, balancing a heavily unbalanced pack, so the top cells are kept near the full voltages over time.

In solar applications, if the panels are covered by a cloud and the charging current drops below the $2 (Termination current limit), which is a successful charging end condition, as otherwise the BMS would not restart the charging unless the charger side voltage drop below $5 (Minimum charger voltage) and come back up, which the BMS would interpret as the charger being disconnected and reconnected. $43 allows the charging to restart without disconnecting the charger, after the set time, which in solar application could be set to a few seconds, so the BMS "actively checks" if there is positive current/power available towards the battery.