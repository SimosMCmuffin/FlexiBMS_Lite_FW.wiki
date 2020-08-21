Pinout for the BMS

![](https://esk8-news-objects.s3.dualstack.us-east-1.amazonaws.com/uploads/original/3X/b/8/b821497a6b34412a1911d6c335a39098e774bcc4.jpeg) ![](https://esk8-news-objects.s3.dualstack.us-east-1.amazonaws.com/uploads/original/3X/6/5/65b0edb70ebccfbe295efcbb6931cd36e0bd213b.jpeg)

| Pin name | Description |
| --- | --- |
| BAT+ | Battery pack's positive terminal connection |
| BAT- | Battery pack's negative terminal connection |
| CHG+ | Charger's positive connection |
| CHG- | Charger's negative connection |
| CANH | CAN-HIGH signal |
| CANL | CAN-LOW signal |
| CAN-GND | Connection to BMS' ground through a 120R resistor, can be used with OPTO-ENABLE signal |
| OPTO-ENABLE | Positive input to the opto-isolator to wake-up/enable the BMS. Accepts voltage between 3V-50V |
| RX/SDA | GPIO/USART_RX/I2C_SDA signal |
| TX/SCL | GPIO/USART_TX/I2C_SCL signal |
| GND | Direct connection to BMS' GND |
| +3V3 | +3V3 linear regulator output, max load 200 mA (shared with +5V output) |
| +5V | +5V buck regulator output, max load 200 mA (shared with +3V3 output) |
| EXT-NTC | External NTC-temperature probe connection. Use a 10k resistance @ 25C NTC, beta-value can be configured |
| Cell- 0-12 | Pack cell connections |

Here are the connections for the test points (TPx). They are used for the MCU's (STM32L433__) programming connections with a SWD-programmer.
| Pin name | Description |
| --- | --- |
| TP1 | +3V3 |
| TP2 | GND |
| TP3 | SWDIO |
| TP4 | SWCLK |
| TP5 | RESET |