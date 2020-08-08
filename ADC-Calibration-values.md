When the BMS' go through QC-testing their ADC-calibration values are also calculated, recorded and sent to the customer with their unit on the ESD protective packaging. These values are used to correct the largest gain difference caused by component tolerances, but the parameters are open to users own calibration values as well, in case they want to tune the gains and offsets of the ADC results.

 
Example picture of the calibration values on the ESD bag of the BMS.

![](https://esk8-news-objects.s3.dualstack.us-east-1.amazonaws.com/uploads/original/3X/2/1/21315484a91791e318c1ddd67b3dbdce2de3446c.jpeg)

These values need to be entered to the following respective parameters for the calibration values to be applied.

| Par.# | Name | Description |
| --- | --- | --- |
| $19 | ADC_chan_gain_0 | Gain calibration value for AD-conversion for **Pack voltage**, _0.0-2.0_ [float] {1.0000} |
| $21 | ADC_chan_gain_1 | Gain calibration value for AD-conversion for **Charger voltage**, _0.0-2.0_ [float] {1.0000} |
| $23 | ADC_chan_gain_2 | Gain calibration value for AD-conversion for **Charge current**, _0.0-2.0_ [float] {1.0000} |

AKA in this example case you would enter

`$19=1.0129`

`$21=1.0226`

`$23=1.0147`

into the serial terminal to write the values to the correct parameters.