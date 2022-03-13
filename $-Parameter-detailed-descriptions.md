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
Functionally identical to $13, but uses the temperature sensors placed on the BMS itself.

## $16 (Maximum allowed BMS temperature)
Functionally identical to $14, but uses the temperature sensors placed on the BMS itself.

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

Can be set to lower sampling if wanting to check the true jitter amount in the readings. After changing the parameter and saving them to the flash, the MCU needs to be reset for the ADC to be initialized with the new oversampling setting.

## $31 (Stay active time)