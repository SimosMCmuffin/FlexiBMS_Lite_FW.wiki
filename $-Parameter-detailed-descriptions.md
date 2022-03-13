## $0 (Battery pack S-count)
This parameter is used to tell the BMS how many series cells (S-count) are in the connected battery pack. If the sensed cell voltages are outside of expected values, then the BMS will go into a fault state and stop the charging to protect the battery.

For example, if you have a 10S pack, but you have accidentally configured the BMS for a 9S ($0=9) pack, then in this case, this would trigger a ("CELL10_VOLT_ERROR"), because cell #10 would be showing a normal cell voltage, when it shouldn't.

Alternatively, if you had a 10S pack, but you have accidentally configured the BMS for a 11S ($0=11) pack, then in this case, this would trigger a ("CELL11_LOW_VOLT"), because cell #11 would be showing a cell voltage below the allowed limit.

In either above described situation, the BMS would not attempt to charge the battery, if a charger is detected, but stay in a fault-state, showing a red LED on the on-board status LED.

## $1 (Maximum charging current)
The maximum allowed charging current allowed to flow to the battery during charging. Current values sensed above this value trigger a fault state (fault name: "HIGH_CHG_CURR") and stop the charging.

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