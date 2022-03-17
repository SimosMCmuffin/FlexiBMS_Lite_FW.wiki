### FW 0.19

List of all configurable parameters and their descriptions available.
More detailed descriptions for all parameters can be found [HERE](https://github.com/SimosMCmuffin/FlexiBMS_Lite_FW/wiki/$-Parameter-detailed-descriptions)

| Par.# | Name | Description (units) [var.type] {default value} |
| --- | --- | --- |
| $0 | packCellCount | Number of series cells in the battery pack, _0;3-12_ (S-count) [uint] {12} |
| $1 | maxChgCurr | Max allowed charging current, if charging current goes above this, triggers fault "HIGH_CHG_CURR" and halts charging, _0-12000_ (mA) [uint] {6500} |
| $2 | termCurr | Charging termination current limit, once current falls below this, the charging will be terminated, _0-12000_ (mA) [uint] {300} |
| $3 | minCellVolt | Minimum allowed cell voltage, if any cell is below this, they are counted as not detected and will trigger "CELLxx_LOW_VOLT" fault and halts charging, _0-5000_ (mV) [uint] {2000} |
| $4 | maxCellVolt | Maximum allowed cell voltage, if any cell is above this they are counted as over voltage'd and will trigger "CELLxx_HIGH_VOLT" fault and halts charging, _0-5000_ (mV) [uint] {4250} |
| $5 | minChgVolt | Charger minimum detection voltage, charger is detected as "connected" once the charger's voltage goes above this, _0-55000_ (mV) [uint] {10000} |
| $6 | maxChgVolt | Charger maximum allowed voltage, if charger voltage goes above this, triggers "HIGH_CHARGER_VOLT" fault and halts charging, _0-55000_ (mV) [uint] {55000} |
| $7 | minPackVolt | Minimum allowed pack voltage, if pack voltage below this, triggers "LOW_PACK_VOLT" fault and halts charging, used if $0 (packCellCount) is configured as '0', _0-55000_ (mV) [uint] {7000} |
| $8 | maxPackVolt | Maximum allowed pack voltage, if pack voltage above this, triggers "HIGH_PACK_VOLT" fault and halts charging, used if $0 (packCellCount) is configured as '0', _0-55000_ (mV) [uint] {52000} |
| $9 | termCellVolt | Charging cell voltage termination limit, once any cell goes above this voltage during charging, the charging will be terminated, used if $0 (packCellCount) is configured between '3-12', _0-5000_ (mV) [uint] {4180} |

| Par.# | Name | Description |
| --- | --- | --- |
| $10 | termPackVolt | Charging pack voltage termination limit, once pack goes above this voltage during charging, the charging will be terminated, used if $0 (packCellCount) is configured as '0', _0-55000_ (mV) [uint] {50400} |
| $11 | cellBalVolt | Allow balancing a cell once it's voltage goes above this, _0-5000_ (mV) [uint] {4150} |
| $12 | cellDiffVolt | Max allowed difference between lowest and highest cell, aka. if set to 10(mV) then BMS will balance the pack trying to bring all the cells within 10mV between the lowest and the highest cell, _0-5000_ (mV) [uint] {10} |
| $13 | minNTCtemp | Lowest allowed external NTC-temperature probe reading for charging, if temperature below this, triggers "LOW_NTC_TEMP" fault and halts charging, disabled if set to '0', _0-500_ (Kelvin) [uint] {0} |
| $14 | maxNTCtemp | Highest allowed external NTC-temperature probe reading for charging, if temperature above this, triggers "HIGH_NTC_TEMP" fault and halts charging, disabled if set to '0', _0-500_ (Kelvin) [uint] {0} |
| $15 | minBMStemp | Lowest allowed PCB-temperature reading for charging, if temperature below this, triggers "LOW_BMS_TEMP" fault and halts charging, disabled if set to '0', _0-500_ (Kelvin) [uint] {260} |
| $16 | maxBMStemp | Highest allowed PCB-temperature reading for charging, if temperature above this, triggers "HIGH_BMS_TEMP" fault and halts charging, disabled if set to '0', _0-500_ (Kelvin) [uint] {330} |
| $17 | alwaysBalancing | Allows cell balancing to occur outside charging situation, useful to allow very un-balanced pack to balance without leaving a charger connected, set to '1' to enable, _0;1_ [bool] {0} |
| $18 | refreshWaitTime | Time to wait in the fault state, if a fault is triggered during charging, after which restarting charging is attempted, if faults have cleared, in the fault state charging is halted, _0-1000_ (s) [uint] {30} |
| $19 | ADC_chan_gain_0 | Gain calibration value for AD-conversion for **Pack voltage**, _0.0-2.0_ [float] {1.0000} |

| Par.# | Name | Description |
| --- | --- | --- |
| $20 | ADC_chan_offset_0 | Offset calibration value for AD-conversion for **Pack voltage**, _0.0-10000.0_ [float] {0.0} |
| $21 | ADC_chan_gain_1 | Gain calibration value for AD-conversion for **Charger voltage**, _0.0-2.0_ [float] {1.0000} |
| $22 | ADC_chan_offset_1 | Offset calibration value for AD-conversion for **Charger voltage**, _0.0-10000.0_ [float] {0.0} |
| $23 | ADC_chan_gain_2 | Gain calibration value for AD-conversion for **Charge current**, _0.0-2.0_ [float] {1.0000} |
| $24 | ADC_chan_offset_2 | Offset calibration value for AD-conversion for **Charge current**, _0.0-10000.0_ [float] {0.0} |
| $25 | ADC_chan_gain_3 | Gain calibration value for AD-conversion for **External NTC-temperature probe**, _0.0-2.0_ [float] {1.0000} |
| $26 | ADC_chan_offset_3 | Offset calibration value for AD-conversion for **External NTC-temperature probe**, _0.0-10000.0_ [float] {0.0} |
| $27 | ADC_chan_gain_4 | Gain calibration value for AD-conversion for **MCU internal temperature**, _0.0-2.0_ [float] {1.0000} |
| $28 | ADC_chan_offset_4 | Offset calibration value for AD-conversion for **MCU internal temperature**, _0.0-10000.0_ [float] {0.0} |
| $29 | extNTCbetaValue | Beta-value for external NTC-temperature probe, note. probe should be of 10kOhm resistance at 25 Celsius, _0-5000_ [uint] {3380} 

| Par.# | Name | Description |
| --- | --- | --- |
| $30 | AdcOversampling | MCU's internal ADC's oversampling ratio, _1;2;4;8;16_ [uint] {16} |
| $31 | stayActiveTime | How long BMS stays in active mode before going to low-power standby mode, _0-10000_ (hours) [uint] {100} |
| $32 | keep5ValwaysOn | Allows BMS to keep the 5V buck converter always on, even in low-power mode, note. increases quiescent current, set to '1' to enable, _0;1_ [bool] {0} |
| $33 | balTempRatio | Value used to dynamically set the max allowed balancing resistors to be on at any time based on the maxBMStemp($16) and measured board temperature, equation for the max allowed balancing resistors is [(maxBMStemp - currentBMStemp)/balTempRatio], uses old static max resistors on of 6 if value set to '0', _0-10_ [uint] {3} |
| $34 | storageCellVoltage | If storage discharging is enabled, then this is the voltage the cells will be discharged to, _0-5000_ (mV) [uint] {3800} |
| $35 | timeToStorageDischarge | How many hours to wait since last charging event to start the storage discharging, set value to '0' to disable, _0-65000_ [uint] {0} |
| $36 | canActivityTick | CAN activity status LED tick, good for testing that the BMS is receiving CAN traffic, _0;1_ [bool] {0} |
| $37 | canID | CAN ID number for this BMS unit, if using multi-BMS setups, all BMS' need to have unique CAN ID, _10-100_ [uint] {10} |
| $38 | duringStandby5vOn | if set to 1, keeps 5V regulator on if activeTimer is not expired even if USB, charger or Opto not active, _0;1_ [bool] {0} |
| $39 | canRxRefreshActive | Up to how many minutes a CAN-frame reception can extend activeTimer, set to 0 to disable, _0-60000_ (min) [uint] {0} |

| Par.# | Name | Description |
| --- | --- | --- |
| $40 | canWakeUp | Can be used to allow CAN activity to wake-up the BMS from sleep, increases sleep mode quiescent current slightly, set to 0 to disable, _0;1_ [bool] {0} |
| $41 | parallelPackCount | How many parallel packs there are in addition to this unit, set to 0 to disable, _0-3_ [uint] {0} |
| $42 | currentVoltageRatio | Current voltage ratio for parallel packs starting charging, set to 0 for no scaling/compensation, _0-255_ [uint] {0} |
| $43 | restartChargTime | How much time to wait before attempting to restart charging from a non-fault charging end, set to 0 to disable, _0-60000_ [uint] {0} |

### FW 0.7

List of all configurable parameters and their descriptions available.

| Par.# | Name | Description (units) [var.type] {default value} |
| --- | --- | --- |
| $0 | packCellCount | Number of series cells in the battery pack, _0;3-12 _[uint] {12} |
| $1 | maxChgCurr | Max allowed charging current, if charging current goes above this, triggers fault "HIGH_CHG_CURR" and halts charging, _0-10000_ (mA) [uint] {6500} |
| $2 | termCurr | Charging termination current limit, once current falls below this, the charging will be terminated, _0-10000_ (mA) [uint] {300} |
| $3 | minCellVolt | Minimum allowed cell voltage, if any cell is below this, they are counted as not detected and will trigger "CELLxx_LOW_VOLT" fault and halts charging, _0-5000_ (mV) [uint] {2000} |
| $4 | maxCellVolt | Maximum allowed cell voltage, if any cell is above this they are counted as over voltage'd and will trigger "CELLxx_HIGH_VOLT" fault and halts charging, _0-5000_ (mV) [uint] {4250} |
| $5 | minChgVolt | Charger minimum detection voltage, charger is detected as "connected" once the charger's voltage goes above this, _0-55000_ (mV) [uint] {10000} |
| $6 | maxChgVolt | Charger maximum allowed voltage, if charger voltage goes above this, triggers "HIGH_CHARGER_VOLT" fault and halts charging, _0-55000_ (mV) [uint] {55000} |
| $7 | minPackVolt | Minimum allowed pack voltage, if pack voltage below this, triggers "LOW_PACK_VOLT" fault and halts charging, used if $0 (packCellCount) is configured as '0', _0-55000_ (mV) [uint] {7000} |
| $8 | maxPackVolt | Maximum allowed pack voltage, if pack voltage above this, triggers "HIGH_PACK_VOLT" fault and halts charging, used if $0 (packCellCount) is configured as '0', _0-55000_ (mV) [uint] {52000} |
| $9 | termCellVolt | Charging cell voltage termination limit, once any cell goes above this voltage during charging, the charging will be terminated, used if $0 (packCellCount) is configured between '3-12', _0-5000_ (mV) [uint] {4180} |

| Par.# | Name | Description |
| --- | --- | --- |
| $10 | termPackVolt | Charging pack voltage termination limit, once pack goes above this voltage during charging, the charging will be terminated, used if $0 (packCellCount) is configured as '0', _0-55000_ (mV) [uint] {50400} |
| $11 | cellBalVolt | Allow balancing a cell once it's voltage goes above this, _0-5000_ (mV) [uint] {4150} |
| $12 | cellDiffVolt | Max allowed difference between lowest and highest cell, aka. if set to 10(mV) then BMS will balance the pack trying to bring all the cells within 10mV between the lowest and the highest cell, _0-5000_ (mV) [uint] {10} |
| $13 | minNTCtemp | Lowest allowed external NTC-temperature probe reading for charging, if temperature below this, triggers "LOW_NTC_TEMP" fault and halts charging, disabled if set to '0', _0-500_ (Kelvin) [uint] {0} |
| $14 | maxNTCtemp | Highest allowed external NTC-temperature probe reading for charging, if temperature above this, triggers "HIGH_NTC_TEMP" fault and halts charging, disabled if set to '0', _0-500_ (Kelvin) [uint] {0} |
| $15 | minBMStemp | Lowest allowed PCB-temperature reading for charging, if temperature below this, triggers "LOW_BMS_TEMP" fault and halts charging, disabled if set to '0', _0-500_ (Kelvin) [uint] {260} |
| $16 | maxBMStemp | Highest allowed PCB-temperature reading for charging, if temperature above this, triggers "HIGH_BMS_TEMP" fault and halts charging, disabled if set to '0', _0-500_ (Kelvin) [uint] {330} |
| $17 | alwaysBalancing | Allows cell balancing to occur outside charging situation, useful to allow very un-balanced pack to balance without leaving a charger connected, set to '1' to enable, _0;1_ [bool] {0} |
| $18 | refreshWaitTime | Time to wait in the fault state, if a fault is triggered during charging, after which restarting charging is attempted, if faults have cleared, in the fault state charging is halted, _0-1000_ (s) [uint] {30} |
| $19 | ADC_chan_gain_0 | Gain calibration value for AD-conversion for **Pack voltage**, _0.0-2.0_ [float] {1.0000} |

| Par.# | Name | Description |
| --- | --- | --- |
| $20 | ADC_chan_offset_0 | Offset calibration value for AD-conversion for **Pack voltage**, _0.0-10000.0_ [float] {0.0} |
| $21 | ADC_chan_gain_1 | Gain calibration value for AD-conversion for **Charger voltage**, _0.0-2.0_ [float] {1.0000} |
| $22 | ADC_chan_offset_1 | Offset calibration value for AD-conversion for **Charger voltage**, _0.0-10000.0_ [float] {0.0} |
| $23 | ADC_chan_gain_2 | Gain calibration value for AD-conversion for **Charge current**, _0.0-2.0_ [float] {1.0000} |
| $24 | ADC_chan_offset_2 | Offset calibration value for AD-conversion for **Charge current**, _0.0-10000.0_ [float] {0.0} |
| $25 | ADC_chan_gain_3 | Gain calibration value for AD-conversion for **External NTC-temperature probe**, _0.0-2.0_ [float] {1.0000} |
| $26 | ADC_chan_offset_3 | Offset calibration value for AD-conversion for **External NTC-temperature probe**, _0.0-10000.0_ [float] {0.0} |
| $27 | ADC_chan_gain_4 | Gain calibration value for AD-conversion for **MCU internal temperature**, _0.0-2.0_ [float] {1.0000} |
| $28 | ADC_chan_offset_4 | Offset calibration value for AD-conversion for **MCU internal temperature**, _0.0-10000.0_ [float] {0.0} |
| $29 | extNTCbetaValue | Beta-value for external NTC-temperature probe, note. probe should be of 10kOhm resistance at 25 Celsius, _0-5000_ [uint] {3380} |

| Par.# | Name | Description |
| --- | --- | --- |
| $30 | AdcOversampling | MCU's internal ADC's oversampling ratio, _1;2;4;8;16_ [uint] {16} |
| $31 | stayActiveTime | How long BMS stays in active mode before going to low-power standby mode, _0-10000_ (hours) [uint] {100} |
| $32 | keep5ValwaysOn | Allows BMS to keep the 5V buck converter always on, even in low-power mode, note. increases quiescent current, set to '1' to enable, _0;1_ [bool] {0} |
| $33 | balTempRatio | Value used to dynamically set the max allowed balancing resistors to be on at any time based on the maxBMStemp($16) and measured board temperature, equation for the max allowed balancing resistors is [(maxBMStemp - currentBMStemp)/balTempRatio], uses old static max resistors on of 6 if value set to '0', _0-10_ [uint] {3} |
| $34 | storageCellVoltage | If storage discharging is enabled, then this is the voltage the cells will be discharged to, _0-5000_ (mV) [uint] {3800} |
| $35 | timeToStorageDischarge | How many hours to wait since last charging event to start the storage discharging, set value to '0' to disable, _0-65000_ [uint] {0} |