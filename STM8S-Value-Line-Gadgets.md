## The Case for Tinkering with STM8S: Chinese Gadgets

Compared to other low-end uCs, ST8S Value Line µCs, e.g. [STM8S003F3P6][S003] or [STM8S103F3P6][S103] not only have a very competitive price (down to $0.15), but due to powerful on-chip peripherals they also offer an excellent value/price ratio.

For this reason they appear in many cheap Chinese boards:

* a simple STM8S103F3 breakout board costs less than $0.70
* [ESP-14][] WIFI SoC (ESP8266) for about $2.10 uses an STM8S003F3 as an I/O extender
* [[CN2596|Board CN2596]] DC/DC converter for $1.60 uses an STM8S003F3 as a 7S-LED voltmeter driver
* [[XH-M188|Board XH-M188]] regulated power supply has an STM8S003F3 for the set-point UI
* [[W1209|Board W1209]] thermostat unit for $1.50 features a relay, 3 digit LED display, 3 keys
* many thermostat boards in the $2.00 to $4.00 range, e.g. [[W1219|Board W1219]], [[W1401|Board W1401]] or [[W1701|Board W1701]]
* many more boards, see [[Other Boards|STM8S-Value-Line-Gadgets#Other-Boards]]

The code in this repository aims to give these boards something like an operating system: a REPL console, a dictionary, compiler, interpreter, and basic debugging. The I/O words are "vectored" - through adding a keyboard and a display it's possible to build a mid-70s style 8-bit computer.

Some of the cheap gadgets come complete with "cheap engineering", and sometimes it's a valid question whether the  designer of a board has had any formal electronics training is all but unfounded. However, you can't beat the price, and many of the boards have "commodity status". 

Of course, hobbyists who'd like to create their own hardware design often use an ATMega328 based Arduino clone as the default option. However, it's fun hacking a mass-produced gadget, and the peripherals like keys, relays, and 7S-LED displays come at no additional cost!

[S003]: http://www.st.com/content/ccc/resource/technical/document/datasheet/42/5a/27/87/ac/5a/44/88/DM00024550.pdf/files/DM00024550.pdf/jcr:content/translations/en.DM00024550.pdf
[S103]: http://www.st.com/content/ccc/resource/technical/document/datasheet/ce/13/13/03/a9/a4/42/8f/CD00226640.pdf/files/CD00226640.pdf/jcr:content/translations/en.CD00226640.pdf
[W1209]: https://github.com/TG9541/stm8ef/wiki/STM8S-Value-Line-Gadgets#w1209-thermostat-board
[ESP-14]: https://github.com/TG9541/stm8ef/wiki/STM8S-Value-Line-Gadgets#esp-14 

## Recommended Tools

About $5 are enough to get you started. 

I recommend the following items:

* one or two boards, e.g. an STM8S103F3P6 breakout, and a W1209 thermostat
* an ST-Link-V2 adapter (a cheap USB dongle, or any STM8S/STM32 ST Discovery Board)
* a CH340 USB to RS232 "TTL" converter (or equivalent - an Arduino board will work, too)
* some patch wires (e.g. "Dupont" style - some often come with an ST-Link or an CH340 adapter)

The ICP (in circuit programming) port of most boards is unpopulated, and even breakout boards are shipped with unsoldered header pins. Basic soldering tools should be available, and basic soldering skills are assumed (if not, you may consider getting in touch with a maker group near you for basic training). 

For testing timing critical routines (e.g. interrupt driven communication) a [simple logic analyzer](http://sigrok.org/wiki/MCU123_Saleae_Logic_clone) with [Sigrok](http://sigrok.org/wiki/Main_Page) is very useful.

## STM8S103F3P6 Breakout Board

For experimenting with the STM8S003F3 peripherals the STM8S103F3 breakout board, maybe together with a $1 mini breadboard, is a must-have. I usually use it for testing for I/O, or interrupt routines.

The cheapest generic boards (without crystal) have the following features:

* very low cost (about $0.60)
* STM8S103F3P6 (8K Flash, 1K RAM, 640 bytes EEPROM), no crystal
* 4 Pin SWIM target interface (connects 1:1 to the ST-LINK SWIM connector) 
* a reset switch
* a Micro USB connector for power supply (with 3.3V regulator, and blue or red "power LED")
* red LED on port B5 for "blinking LED experiment"

For building STM8 eForth for this target run `make BOARD=MINDEV`. Optionally, you can add FORTH words for GPIO addresses by setting `WORDS_HWREG = 1` in `MINDEV/globalconfig.h`. 

The LED is mapped to bit0 of the `OUT!` word. A simply "interactive blinky" for the console might look like this:

```
( Blinky using the background task timer. To stop it tap the enter key twice )
: blinky BEGIN TIM $40 / OUT! NUF? UNTIL ;
blinky
```

Note that for battery powered devices one might want to remove the 3.3V regulator and the power LED. When providing power supply through an ST-LINK adapter, make sure to use 3.3V (otherwise the 3.3 V regulator on the backside of the board gets very hot).

## W1209 thermostat board

W1209 (actually XH-W1209 from [SmartClima][]), a very low cost thermostat unit, is a very interesting target for hacking. At price of about $1.50 it's a rather complete µC board with I/O (analog input, relay, display, keys), and apart from its primary use as a thermostat it can be applied for many simple automation, timing, or control tasks. 

[The page "Board W1209"](Board-W1209) contains a detailed hardware description, and programming examples.

## C0135 "STM8S103 Relay Control Board"

A "Nano PLC" of sorts, also marketed "Relay Board-4", or "C0135", but otherwise unbranded. It offers 4 relays (NO, NC), 4 input terminals, and an RS485 interface. It's an interesting product for a price from $8.99, but of course, it also has shortcomings (like input terminals connected to unprotected 3.3V port pins!). On Aliexpress, the product search for ["5V 4 Channel Relay Module + STM8S103 relay control board mini system board"][C0135], or "STM8S103 relay". 

See [[Board C0135]] for a detailed description.

## ESP-14

STM8S003F3 µC and ESP8266 SoC in the same package as the ESP-12. As it's not difficult to control the ESP8266 power supply from the STM8S003F3, this module should be an interesting target for creating very low power IoT devices.

@hexagon5un published an article about [building a WiFi connected IoT device with the ESP-14, MQTT, and STM8EF](http://hackaday.com/2017/02/13/hacking-on-the-weirdest-esp-module/) on Hackaday. The [project sources and docs](https://github.com/hexagon5un/hackaday_esp-14_power_meter) are here on GitHub!

The ESP-14 has the following properties:

* Independent power supply of both µC and SoC
* all STM8S003F3 µC pins broken out
* one ESP8266 SoC pin broken out
* ESP8266 SoC pre-programmed with "WIFI modem" code
* µC and SoC UART pins connected internally, but accessible on the outside

More info [here](https://gregwareblog.wordpress.com/category/esp8266/).

## XH-M188

The [XH-M188][XH-M188-1] is a cheap regulated power supply advertised as "XH-M188 numerical control voltage regulation module", and rated "0-12V 1.5A 18W". 

See [[Board XH-M188]] for a detailed description.

## Other Boards

Judging from product pictures (or other evidence), many XH-Mxxx or XH-Wxxxx labeled boards from the usual Chinese market sites are STM8S003F3P6 based. Some of them are extremely cheap, others are in the $10-$20 range but have some interesting features (e.g. XH-M114, XH-M117, XH-M128, XH-M129, XH-M158, XH-M188, XH-M194, XH-M196,XH-M203, XH-M205, XH-M207, XH-M241, XH-M602, XH-M603, XH-M604 ...)

SmartClima boards like the (XH-)W1209 are likely to work, and at least the following boards are STM8 based: XH-W1210, XH-W1219, XH-W1301, XH-W1302, XH-W1304, XH-W1308, XH-W1313, XH-W1403, XH-W1403, XH-W1411, XH-W1501, XH-W1503, XH-W1504, XH-W1505, XH-W1601, XH-W1701, XH-W1702, XH-W1711, XH-W2100, XH-W2101, XH-W3001, and XH-W3002.

Some SmartClima thermostat unit have a plastic case or a have a front panel, e.g. [XH-W3002 thermostat](https://www.aliexpress.com/item/XH-W3001-digital-thermostat-temperature-switch-microcomputer-temperature-controller-temperature-control-switch-temperature-contr/32759153318.html) 3 digits LED, 2 keys), or [XH-W3001 thermostat](https://www.aliexpress.com/item/XH-W3001-digital-thermostat-temperature-switch-microcomputer-temperature-controller-temperature-control-switch-temperature-contr/32759153318.html) (similar, maybe with "220V" power supply)

It's best if the serial port pins are easily accessible on headers, but this only applies to a small fraction of the boards. TG9541/STM8EF provides support for all boards that have at least one free GPIO (e.g. PD1/SWIM on the ICP header), and in many cases sharing the communication port with another functions is possible.

There are many cheap 3 or 4 digit voltmeter, some of which are STM8S003F3P6 bases. Unfortunately most of them lack a "brand" or generic "module name". If you order a "3 digit voltmeter" on the description alone, there's no way to know what you'll get. In some cases the device you receive might not have the same design as what somebody described on the Web. Also be aware that some vendors might use a popular keyword, like STM8S003, to improve their search engine rating. Once a suitable board has been identified, it's best to order the required quantity from the same seller right away.

Here is a starting point for searching STM8S based voltmeters:

* [0.36inch 4 Digit Digital Panel Voltmeter 0-33V][O2], see [Hacking a cheap voltmeter](http://www.ba0sh1.com/2013/07/26/hacking-a-cheap-led-voltmeter/)
* [3 Digit digital volt meter][O5] (search: STM8S003 LED)

There are many other more or less cheap devices available that *might be* based on STM8S µCs, here are a few: 

* [STM8S103 one way relay module ][O4], all µC pins available on headers 
* [STM8S003F3 4 Digit digital timing module][O1]
* [3 Digit digital timing module][O3]

If you apply the code to any STM8 based target, the author would be happy to hear from you! 

[O1]: http://www.aliexpress.com/item/STM8S003F3-Digital-Timing-Module-Timer-Module-with-Display-for-Arduino-Raspberry/32434946475.html?spm=2114.01010208.3.2.nnhAnd&ws_ab_test=searchweb201556_10,searchweb201602_4_10037_10017_507_10032_401,searchweb201603_9&btsid=adac558f-2a64-4f30-b33e-597351ab0904
[O2]: http://www.aliexpress.com/item/Free-Shipping-0-36inch-4-Digit-Digital-Panel-Voltmeter-0-33V-Red-LED-Voltmeter/986850695.html?spm=2114.01010208.3.240.c07rMY&ws_ab_test=searchweb201556_10,searchweb201602_4_10037_10017_507_10032_401,searchweb201603_9&btsid=a5a52d5f-4554-48a5-823a-c81ed72a22ce
[O3]: http://www.aliexpress.com/item/1pcs-LED-Display-DC-12V-Digital-Delay-Timer-Control-Switch-Module-PLC-Automation-Wholesale/32581650449.html?spm=2114.01010208.3.18.7mfACO&ws_ab_test=searchweb201556_10,searchweb201602_4_10037_10017_507_10032_401,searchweb201603_9&btsid=fd8e177f-9fdd-4a06-a52a-38a20fdd6d85
[O4]: http://www.aliexpress.com/item/STM8S103-one-way-relay-module-delay-relay-module-two-development/32477605318.html?spm=2114.01010208.3.88.bl41Xw&ws_ab_test=searchweb201556_8,searchweb201602_4_10037_10017_507_10032,searchweb201603_1&btsid=35a87aea-e76b-46d3-ab5e-1b3d29412428
[O5]: http://www.aliexpress.com/item/STM8S003-With-reverse-connection-protection-Led-Digital-Voltmeter-head/32609007605.html?spm=2114.01010208.3.9.L4MkhT&ws_ab_test=searchweb201556_0,searchweb201602_3_10037_10017_405_507_10033_10032,searchweb201603_3&btsid=6dced02e-de1d-4edc-bc91-a39bf9d84bcb
[SmartClima]: http://www.smartclima.com/temperature-control-devices.htm