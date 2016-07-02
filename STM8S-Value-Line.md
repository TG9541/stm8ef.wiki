In China, low-end "ST8S Value Line" µCs like the STM8S003F3 and the STM8S103F3, are so cheap that breakout boards are available for $0.77 (STM8S103F3), a [W1209](W1209/Info.md) temperature control unit for $1.56, or a [ESP-14](./ESP-14/Info.md) WIFI SoC with ESP8266 and STM8S003F3 for $2.09 (looked up on *Aliexpress* on 12/Jun/2016). 

## STM8S Programming Primers

### Linux primers

All using the low cost STM8S103F3 breakout board, a low cost ST-LINK V2 clone, SDCC, and [stm8flash](https://github.com/johnkok/stm8flash):

* [How to Program STMicro STM8S $1 Board in Linux](http://www.cnx-software.com/2015/04/13/how-to-program-stm8s-1-board-in-linux/): concentrates on the version of SDCC, and debugging. Some interesting links. 

* [Getting started with stm8 development using free software: Serial output on some cheap STM8S board](http://www.colecovision.eu/stm8/STM8S003F3%20Dev%20Board%20Power%20Input%20Onboard%203V3%20Regulator.shtml): primer concentrates on stm8flash, SDCC and serial communication

* [STM8 Relay board control](http://www.ioko.eu/projects/iot-internet-of-things/stm8-usb-relay-board-control/): RS232 controlled relay board

### Other primers
* [Blinking LED](http://embedonix.com/articles/embedded-projects/getting-started-with-stm8-development-part-1-blinking-a-led/): IAR workbench, different STM8S103F3 breakout, same ST-LINK V2 clone 

## China Gadgets

Besides hobby breakout modules, there are many hackable STM8S003F3 based devices available, and some of them are incredibly cheap!

### Breakout board
* very low cost ($0.77 12/Jun/2016)
* STM8S103F3 (640 bytes EEPROM)
* **no** crystal
* Micro USB for power supply, 3.3V regulator & power LED
* LED for "blinking LED experiments"
* reset switch
* standard 4 Pin SWIM target interface 

### W1209
* Very low cost ($1.80) temperature controller
* 4 Pin SWIM interface unpopulated (pins swapped)
* **no** crystal
* UI: 3 keys, 3 digit LED display
* 10k NTC temperature sensor
* Relay with LED

### B3603
* Not so low-cost ($10), but versatile 
* Buck DC-DC LM2596 ("3A", but according to tests 2A is more realistic)
* Constant Voltage / Constant Current 
* LED Driver Module
* Standard 4-pin SWIM & UART interface (logic level)
* Other models [B3606][B3603_4] ("6A")
* Hobby community: [Hackaday project][B3603_1], [GitHub][B3603_2], [review in EEVblog ][B3603_3]

[B3603_1]: https://hackaday.io/project/4362-power-supply-b3603-alternative-firmware
[B3603_2]: https://github.com/baruch/b3603
[B3603_3]: http://www.eevblog.com/forum/reviews/b3603-dcdc-buck-converter-mini-review-and-how-the-set-key-could-be-fatal/
[B3603_4]: http://www.aliexpress.com/wholesale?minPrice=&maxPrice=&isBigSale=n&isFreeShip=y&isOnSale=n&isFavorite=n&isRtl=n&isLocalReturn=n&isMobileExclusive=n&shipCountry=de&shipFromCountry=&shipCompanies=&SearchText=B3606&CatId=0&g=y&initiative_id=SB_20160628100610&needQuery=y

### ESP-14

STM8S003F3 µC and ESP8266 SoC in the same package as the ESP-12:

* all STM8S003F3 µC pins broken out
* one ESP8266 SoC pin broken out
* µC and SoC UART pins connected internally, but available on the outside
* ESP8266 SoC pre-programmed with "WIFI modem" code
* Independent power supply of both µC and SoC

As it's not difficult to control the ESP8266 power supply from the STM8S003F3, this module should be an interesting target for creating very low power IoT devices. More info [here](https://gregwareblog.wordpress.com/category/esp8266/).

#### C0135

Product description ["5V 4 Channel Relay Module + STM8S103 relay control board mini system board"][C0135], or search *STM8S103 relay*. Interesting product for the price of $8.99, but it has some shortcomings: 

* STM8S103F3, SWIM interface non-standard (pins swapped)
* Most likely questionable design (opto coupled relay drivers, virtually unprotected inputs) 
* RS485 interface (probably MODBUS), RX/TX *TTL* on 4 pin header

[C0135]: http://www.aliexpress.com/item/5V-4-Channel-Relay-Module-STM8S103-relay-control-board-mini-system-board/32556779401.html?spm=2114.01010208.3.2.PTDhgD&ws_ab_test=searchweb201556_8,searchweb201602_4_10037_10017_507_10032,searchweb201603_1&btsid=eae15211-74af-4329-9487-2e554ba287fd

### Others

* [Stm8s003f3 4 Digit digital timing module][O1]
* [3 Digit digital timing module][O3]
* [0.36inch 4 Digit Digital Panel Voltmeter 0-33V][O2], [Hacking a cheap voltmeter](http://www.ba0sh1.com/2013/07/26/hacking-a-cheap-led-voltmeter/)
* [STM8S103 one way relay module ][O4], $8.09. all pins broken out 
* [3 Digit digital volt meter][O5] (search: STM8S003 LED)

[O1]: http://www.aliexpress.com/item/STM8S003F3-Digital-Timing-Module-Timer-Module-with-Display-for-Arduino-Raspberry/32434946475.html?spm=2114.01010208.3.2.nnhAnd&ws_ab_test=searchweb201556_10,searchweb201602_4_10037_10017_507_10032_401,searchweb201603_9&btsid=adac558f-2a64-4f30-b33e-597351ab0904
[O2]: http://www.aliexpress.com/item/Free-Shipping-0-36inch-4-Digit-Digital-Panel-Voltmeter-0-33V-Red-LED-Voltmeter/986850695.html?spm=2114.01010208.3.240.c07rMY&ws_ab_test=searchweb201556_10,searchweb201602_4_10037_10017_507_10032_401,searchweb201603_9&btsid=a5a52d5f-4554-48a5-823a-c81ed72a22ce
[O3]: http://www.aliexpress.com/item/1pcs-LED-Display-DC-12V-Digital-Delay-Timer-Control-Switch-Module-PLC-Automation-Wholesale/32581650449.html?spm=2114.01010208.3.18.7mfACO&ws_ab_test=searchweb201556_10,searchweb201602_4_10037_10017_507_10032_401,searchweb201603_9&btsid=fd8e177f-9fdd-4a06-a52a-38a20fdd6d85
[O4]: http://www.aliexpress.com/item/STM8S103-one-way-relay-module-delay-relay-module-two-development/32477605318.html?spm=2114.01010208.3.88.bl41Xw&ws_ab_test=searchweb201556_8,searchweb201602_4_10037_10017_507_10032,searchweb201603_1&btsid=35a87aea-e76b-46d3-ab5e-1b3d29412428
[O5]: http://www.aliexpress.com/item/STM8S003-With-reverse-connection-protection-Led-Digital-Voltmeter-head/32609007605.html?spm=2114.01010208.3.9.L4MkhT&ws_ab_test=searchweb201556_0,searchweb201602_3_10037_10017_405_507_10033_10032,searchweb201603_3&btsid=6dced02e-de1d-4edc-bc91-a39bf9d84bcb

