Here's the minimum initial parameters to configure on the BMS when you start using it.

Once you get to using it a bit more, you can then configure more parameters to your liking and how you want to run your pack, so check the parameters list and what they do from here https://github.com/SimosMCmuffin/FlexiBMS_Lite_FW/wiki/List-of-All-Parameters

### If using cell sensing/balancing

| Par.# | Name | Description (units) [var.type] {default value} |
| --- | --- | --- |
| $0 | packCellCount | Number of series cells in the battery pack, _0;3-12 _[uint] {12} |
| $1 | maxChgCurr | Max allowed charging current, if charging current goes above this, triggers fault "HIGH_CHG_CURR" and halts charging, _0-10000_ (mA) [uint] {6500} |
| $2 | termCurr | Charging termination current limit, once current falls below this, the charging will be terminated, _0-10000_ (mA) [uint] {300} |

### If not using cell sensing/balancing (just pack terminals)
| Par.# | Name | Description (units) [var.type] {default value} |
| --- | --- | --- |
| $0 | packCellCount | Set to 0, _0;3-12 _[uint] {12} |
| $1 | maxChgCurr | Max allowed charging current, if charging current goes above this, triggers fault "HIGH_CHG_CURR" and halts charging, _0-10000_ (mA) [uint] {6500} |
| $2 | termCurr | Charging termination current limit, once current falls below this, the charging will be terminated, _0-10000_ (mA) [uint] {300} |
| $7 | minPackVolt | Minimum allowed pack voltage, if pack voltage below this, triggers "LOW_PACK_VOLT" fault and halts charging, used if $0 (packCellCount) is configured as '0', _0-55000_ (mV) [uint] {7000} |
| $8 | maxPackVolt | Maximum allowed pack voltage, if pack voltage above this, triggers "HIGH_PACK_VOLT" fault and halts charging, used if $0 (packCellCount) is configured as '0', _0-55000_ (mV) [uint] {52000} |
| $10 | termPackVolt | Charging pack voltage termination limit, once pack goes above this voltage during charging, the charging will be terminated, used if $0 (packCellCount) is configured as '0', _0-55000_ (mV) [uint] {50400} |