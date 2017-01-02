## The Case for Tinkering with STM8S: Chinese Gadgets

Low-end "ST8S Value Line" µCs, like the [STM8S003F3P6][S003], or the [STM8S103F3P6][S103], are cheap. So cheap that:

* a simple STM8S103F3 breakout board is available for less than $0.70,
* it's widely used for digital voltmeters for about $1.50,
* the [W1209][] thermostat unit (STM8S003F3P6 relay, 3 digit LED display, 3 keys) for less than $1.50, or 
* the [ESP-14][] WIFI SoC (ESP8266) with an add-on STM8S003F3P6 costs about $2

Of course, for hobbyists who'd like to create their own hardware design, an ATMega328 based Arduino clone is often the default option. However, turning one of the mass-produced gadgets, e.g. a timer, a thermostat, or a voltmeter, or a cheap power supply, into an interactive development kit is fun!

Some of the cheap gadgets come complete with "cheap engineering", and sometimes the the question if the board designer had any formal electronics training is all but unfounded. However, you can't beat the price, and many of the boards often have the status of a commodity. The code in this repository gives these boards something like an operating system (a REPL console, a dictionary, and basic debugging). If the UART pins have been used to control LEDs or relays, code for serial communication via GPIO is provided as a work-around.

[S003]: http://www.st.com/content/ccc/resource/technical/document/datasheet/42/5a/27/87/ac/5a/44/88/DM00024550.pdf/files/DM00024550.pdf/jcr:content/translations/en.DM00024550.pdf
[S103]: http://www.st.com/content/ccc/resource/technical/document/datasheet/ce/13/13/03/a9/a4/42/8f/CD00226640.pdf/files/CD00226640.pdf/jcr:content/translations/en.CD00226640.pdf
[W1209]: https://github.com/TG9541/stm8ef/wiki/STM8S-Value-Line-Gadgets#w1209-thermostat-board
[ESP-14]: https://github.com/TG9541/stm8ef/wiki/STM8S-Value-Line-Gadgets#esp-14 

## Recommended Tools

About $5 are enough to get you started. You'll need:

* one or two boards (I recommend the STM8S103F3P6 breakout and the W1209 thermostat)
* an ST-Link-V2 adapter (cheap USB dongle, or any STM8S/STM32 ST Discovery Board)
* a CH340 USB to RS232 "TTL" converter (or equivalent - an Arduino board will work, too)
* some patch wires (e.g. "Dupont" style - some often come with an ST-Link or an CH340 adapter)

It's also possible to create a late 70s 8-bit computer by adding a keyboard and a display (the I/O words are vectored).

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

The W1209 (actually XH-W1209 from [SmartClima][]) is a very low cost thermostat unit (less than $1.50), and is a very interesting target for hacking. It's a rather complete µC board with I/O (analog input, relay, display, keys), and apart from using it as a thermostat it can be used for many simple automation, timing, or control tasks. The main disadvantage is a lack of communication and input ports. As always: scarcity of resources calls for creativity :-)

The board has the following features:

* STM8S003F3P6 (8K Flash, 1K RAM, 128 bytes EEPROM), 5V operation, no crystal
* 4 Pin SWIM interface (unpopulated, pins swapped), SWIM shared with 7S-LED
* UI: 3 keys, 3 digit LED display
* 10k NTC temperature sensor with 50 cm cable, and connector. 
* Relay (12V solenoid, NO >5A) with red status LED

The STM8S003F3 pins are connected as follows: 

```
Pin	STM	Connected to
1	PD4	7S-Dig1 (200R)
2	PD5	7S-A
3	PD6	Rx,AIN6 ((5.0V-20k)-AIN6-(NTC10k||470nF)-GND)
4	NRST	J2.3
5	PA1	7S-B
6	PA2	7S-F
7	VSS	GND
8	Vcap	C 
9	VDD	+5.0V
10	PA3	Relay (1:on) 2k/10k-NPN,Relay,LED
11	PB5	7S-Dig2 (200R)
12	PB4	7S-Dig3 (200R)
13	PC3	Key "set"
14	PC4	Key "+"
15	PC5	Key "-"
16	PC6	7S-G
17	PC7	7S-C
18	PD1	7S-E / SWIM J.2
19	PD2	7S-DP
20	PD3	7S-D
```

Someone has published the schematics:

![W1209 schematics](http://mgslab.com/wp/wp-content/uploads/2015/12/schematic.jpg)

Please note that `RT 10k` is the NTC, and hopefully the value for `C5` in the schematics is wrong (according to the specs C5 should be between 470nF and 3.3µF).

It's anybody's guess why the relay and the terminals are on the same side of the PCB as the display and the keys (the "set" key is almost hidden between 7S-LED and relay!). Mounting the module behind a front panel requires some tinkering (someone suggested moving the relay to the back of the PCB by drilling an extra hole). However, the W1209 board is so common that $1 laser-cut acrylic boxes are available that work around this oddity.  

### Serial communication through the analog header

The analog input is on PD6, which is also the RS232 RX pin. For using the sensor connector as a communication interface I hacked a half-duplex single wire "communication bus" (the implementation uses STM8S TIM4 to produce a 0.104 ms ticker interrupt for TX timing). Half-duplex works surprisingly well for an interactive console (I had to hack the word `NUF?` a bit to avoid collisions). Future extensions might implement a LIN-style Master-Slave network.

Here is the simple circuit for connecting a USB-RS232 adapter to this "wired-OR" communication bus:

```
             .      .----o CH340 TxD
     (5V)    .      |
       |     .     ---
       |     .     / \  1N4148
      20k    .     ---
       |     .      |
PD6----*----->>-----*----o CH340 RxD
       |     . J1.1 NTC header
       X <- C1 removed, or replaced with max. 22nF
       |     .
       |     .
GND----*----->>----------o CH349 GND
             . J1.2 NTC header
   W1209     .
             .
..............

```

A standard "TTL" interface and a diode are required. The 470nF capacitor "C1" (the one next to the sensor connector) needs to be remove from the W1209 PCB (e.g. use a soldering iron with some extra tin on the tip for better heat transfer to the pads).

Note: due to the rather poor design of the PCB there is a lot of noise on the analog input even if the C1 is in place, and averaging is always necessary. Even a 470nF capacitor doesn't help if it isn't placed close to the µC. According to the STM8S specs, ADC1 has 3pF sampling capacity, and thus a correctly placed 4.7nF should be sufficient for 10 bit accuracy. This said, using the ADC without capacitor works too (after averaging I got the some conversion results). If you'd like to use the connector as a COM-port and also want to apply a capacitor to the analog input, at 9600 bit/s C1=10nF should be OK (Tbit ~ 5τ), and even 22nF should work (Tbit ~ 2τ). 

Please note that the STM8S UART1 also has a half-duplex "bus-mode", where the same GPIO is used intermittently for Rx and Tx. Unfortunately, this mode only works with PD5 (the TX pin).
 
### LED & pushbutton character I/O

For sending FORTH output to the 7-seg LED I implemented the I/O word `E7S` which sends an ASCII char to a 4 char LED pattern buffer. In `W1209/globconfig.inc` it's assigned to the background task. You can even redirect the console I/O to the 7-seg LED (e.g. with `' E7S 'EMIT !`, but the 3 digits are just enough for showing ` ok`). Character output in the background task uses `E7S` by default which makes writing programs that show e.g. measured data very simple. The word `P7S` is at a level lower as it puts an 8 bit LED pattern to the buffer (increasing bit values represent the segments `A` to `DP` in this order). Please note that the 7S-LED multiplex uses the 5ms background task cycle.

In a background task the `?KEY` vector is assigned to `?KEYB` for reading board keys in the same way as `?RX` does in the foreground task for reading characters from the serial interface. The `?KEYB` does a simple translation of the key bit-field value to the characters 'A' to 'G' (with *'set' to A*, *'+' to B*, and *'-' to D*, the translation can be configured in `BKEYCHAR`). There is key repetition by default. At the lowest level, the word `BKEY` reads the board pushbuttons bit-field (with *'set'=1*, *'+'=2*, and *'-'=4*).

### Analog & digital I/O

The words `ADC!` and `ADC@` control the analog inputs: using `ADC!` a channel can be selected, and with `ADC@` the selected channel can be converted, and read. 

The word `OUT!` puts a binary pattern to the outputs (the W1209 has just a relay). `1 OUT!` will activate the relay.

### W1209 example Forth code

[[STM8S eForth Programming]] contains examples for small interactive background tasks that use the W1209 I/O.

## C0135 "STM8S103 Relay Control Board"

A "Nano PLC" of sorts, also marketed "Relay Board-4", or "C0135", but otherwise unbranded. It offers 4 relays (NO, NC), 4 input terminals, and an RS485 interface. It's an interesting product for a price from $8.99, but of course, it also has shortcomings (like input terminals connected to unprotected 3.3V port pins!). On Aliexpress, the product search for ["5V 4 Channel Relay Module + STM8S103 relay control board mini system board"][C0135], or "STM8S103 relay". 

* STM8S103F3P6 controller, SWIM interface (header pins to be retrofitted)
* 8MHz crystal (which can be replaced with 16MHz, but one can also use the HSI to get full performance)
* 3.3V internal supply voltage (not "5V" as in the product title!)
* Questionable inputs design (unprotected), two of them are usable as analog inputs
* RS485 interface (possibly MODBUS is supported in the firmware)
* RX/TX with 3.3V level on 4 pin header

The device came with an unprotected ROM, which is quite unusual. To get it working, I only had to flash the generic `BOARD_CORE` STM8EF, connect a CH340 to the RS232 header, and start a terminal session. Using the Forth console testing the circuits connected to GPIO ports is easy.

The STM8S103F3 pins are connected as follows: 

```
Pin STM	Connected to
-------------------------------------
1   PD4	LED (1:on)
2   PD5	Tx on header J5.2
3   PD6	Rx on header J5.3, diode-OR with RS485
4   NRST	NRST on header J13.2
5   PA1	OSCIN crystal
6   PA2	OSCOUT crystal
7   VSS	GND
8   Vcap	C
9   VDD	+3.3V  
10  PA3	Key "S2" (0:pressed) 
11  PB5	RS485 driver (DE-/RE)
12  PB4	Relay1 (0:on)
13  PC3	Relay2 (0:on)
14  PC4	Relay3 (0:on)
15  PC5	Relay4 (0:on)
16  PC6	IN4
17  PC7	IN3
18  PD1	SWIM on header J13.3
19  PD2	IN2
20  PD3	IN1
```

Board support for the C0135, with some I/O words, can be selected by running `make BOARD=C0135 flash`.

### C0135 design review

Doing a design review with the engineer who made this board would be fun, to say the least:

* Non-existing inputs protection (yes, there are unprotected port pins on screw terminals!), and the lack of 3.3V voltage supply on the terminals, call for very careful use. As the inputs are "Arduino grade", I wouldn't recommend using them for any application where a minimum of robustness and reliability are required. If necessary, design your own protection circuit, and connected it with wires as short as possible. Even a simple header for the inputs (with 3.3V and GND) would have been a better design choice. 

* The PCB space sacrificed for opto-coupled relay drivers is completely wasted. An NPN transistor, and a few resistors, like on the W1209, would have been sufficient. The additional board space could have been used for basic inputs protection circuitry, or at least for placing the ceramic Cs closer to the µC power supply (by the way, what's the purpose of a 220 µF electrolytic capacitor in the µC supply?). 

* The diode-OR for RxD from header J5.3, and the RS485 transceiver is almost pointless, since the RS485 driver is controlled by PB5. Like it is, one can't simply hook up a two channel RS232 analyzer for RX/TX. On the plus side, one can connect a "TTL" 5V RS232 interface without damaging the µC.

[C0135]: http://www.aliexpress.com/item/5V-4-Channel-Relay-Module-STM8S103-relay-control-board-mini-system-board/32556779401.html?spm=2114.01010208.3.2.PTDhgD&ws_ab_test=searchweb201556_8,searchweb201602_4_10037_10017_507_10032,searchweb201603_1&btsid=eae15211-74af-4329-9487-2e554ba287fd

## ESP-14

STM8S003F3 µC and ESP8266 SoC in the same package as the ESP-12. As it's not difficult to control the ESP8266 power supply from the STM8S003F3, this module should be an interesting target for creating very low power IoT devices. More info [here](https://gregwareblog.wordpress.com/category/esp8266/).

* Independent power supply of both µC and SoC
* all STM8S003F3 µC pins broken out
* one ESP8266 SoC pin broken out
* ESP8266 SoC pre-programmed with "WIFI modem" code
* µC and SoC UART pins connected internally, but accessible on the outside

## XH-M188

The [XH-M188][XH-M188-1] is a cheap regulated power supply advertised as "XH-M188 numerical control voltage regulation module", and rated "0-12V 1.5A 18W". 

The module has the following features:

* STM8S003F3P6 (8K Flash, 1K RAM, 128 bytes EEPROM), 5V operation, no crystal
* 4 Pin SWIM interface (unpopulated), PD1/SWIM shared with 7S-A
* UI: 3 keys, 3 digit LED display
* TIP142 Darlington transistor for output
* output voltage set-point by 4.5 kHz PWM with PC6/TIM1_CH1
* L7805 5V regulator for "reference voltage"

I did a quick check:

* the "numerical control" is limited to input of PWM duty-cycle with "+" and "-" key
* there is no digital feedback (analog control with LM358 and TIP142)
* the display value represents "duty cycle * X"
* the output voltage can be adjusted with the help of a trimmer potentiometer
* the LED multiplex clock is about 16xPWM cycles

Due to a bug in the PMW code, every 16th cycle is only about half. This leads to an analog ripple with about 280 Hz, and more importantly to an offset (which can't be compensated with a trimmer). However, the resulting inaccuracy doesn't really matter since the "voltage reference" is a LM7805. The ROM code of the chip is, of course, read-protected.

The schematics of the XH-M188 is unknown, but it seems to be very simple. Besides the power supply (LM7805, SS54), and the output voltage regulator (LM358, TIP182), there is the "numerical control" circuit (STM8S003F3P6, 7S-LED 3361BS common anode, 3 keys with pull-up). The LED display is on a socket, providing access to 11 GPIOs by simply removing the LED display.

The STM8S003F3P6 has the following connections:

```
Pin	STM	Connected to
1	PD4	7S-D (R12 470R)
2	PD5	7S-E (R13 470R)
3	PD6	7S-F (R2 470R)
4	NRST	ICP on header pin 3 
5	PA1	7S-G (R9 470R)
6	PA2	7S-DP (R11 470R)
7	VSS	GND, ICP header pin 4sou
8	Vcap	C
9	VDD	+5.0V, ICP header pin 1
10	PA3	7S-V3 (anode digit 3)
11	PB5	Key "+" (R8 470R to +5V)
12	PB4	Key "-" (R6 470R to +5V)
13	PC3	(unknown)
14	PC4	Key "on/off" (R3 470R to +5V)
15	PC5	7S-V2 (anode digit 2)
16	PC6	PWM (to LP-filter)
17	PC7	8 7S-V1 (anode digit 1)
18	PD1	7S-A (R1 470R), SWIM on ICP header pin 2  
19	PD2     7S-B (R5 470R) 
20	PD3	7S-C (R10 470R)
```

Note that my sample has problems with ICP programming unless a pull-up resistor (e.g. 1k) is applied. This indicates generally poor PCB layout or insufficient decoupling (general neglect of the design rules in [AN2752][]). 

[AN2752]: http://www.st.com/content/ccc/resource/technical/document/application_note/4f/b0/3b/48/33/8a/47/2f/CD00194637.pdf/files/CD00194637.pdf/jcr:content/translations/en.CD00194637.pdf

The output voltage is controlled by the duty cycle of PC6/TIM_CH1. Please note that when PC6 is in input mode the output voltage goes to the maximum (e.g. software error, stuck-at reset). The design doesn't have any fail-safe properties, and consequently unprotected loads can get destroyed by over voltage.

Display value and PC6/TIM1_CH1 duty cycle: 

* "00.1" - 1µs / 221µs
* "02.5" - 32µs / 190µs
* "05.0" - 63µs / 159µs 
* "07.5" - 95µs / 123µs
* "10.0" - 126µs / 96µs 

The maximum output voltage seems to be 11.4 V (at the rated supply voltage of 15 V). The accuracy drops considerable from just below 11V. 

All this doesn't mean that the board is good for nothing. At $4.75 it's a candidate for inexpensive lab equipment for home-brew test automation if certain precautions are taken. However, the only GPIO on a header is also used for the 7S-LED display, and this makes establishing a communication link tricky. As usual, I'll track the progress on working with this board on [hackaday.io][XH-M188-2].

[XH-M188-1]: https://www.aliexpress.com/item/XH-M188-numerical-control-voltage-regulation-module-key-press-control-output-voltage-regulation-module-0V-adjust/32763619632.html?spm=2114.01010208.3.1.vF9L4h
[XH-M188-2]: https://hackaday.io/project/16097-eforth-for-cheap-stm8s-value-line-gadgets/log/50525-introducing-the-xh-m188-board-as-a-new-eforth-target

## B3603
This µC controlled power supply unit already has a hobby hacking community: [Hackaday project][B3603_1], and there is a review, and a reverse engineering discussion at [EEVblog][B3603_3]. The schematics is documented, and an alternative firmware in C is available on [GitHub][B3603_2].

The B3603 module has the following properties:

* Buck DC-DC LM2596 ("3A"), but 1-2A is more realistic)
* Constant Voltage / Constant Current (controlled by the µC)
* detachable µC module with interfaces, 4 digit 7S-LED, and 4 keys
* Standard 4-pin SWIM & UART interface (logic level)

Judging from the available schematics (see links above), the electronics design is a weird hack. The design of the feedback loops for voltage and current is very questionable: a µC was introduced into the [LM2596 feedback loop][B3603_5] which normally has a cycle time of about 6µs and must be carefully tuned. At low load iconditions, the LM2596 is designed to switch between continuous- and non continuous mode, which makes the loop amplification highly non-linear. Now the feedback delay is least 10 times longer (5kHz µC control loop, 150kHz free running LM2596 converter), and the result is at least aliasing with the unsynchronized LM2596 oscillator. What's worse, is the potential for oscillation of the output voltage due to phase shift from different filters. The noise visible on the scope screen pictures on [EEVblog][B3603_3] is telltale.

![B3603 "noise"](http://www.eevblog.com/forum/reviews/b3603-dcdc-buck-converter-mini-review-and-how-the-set-key-could-be-fatal/?action=dlattach;attach=130409;image;PHPSESSID=00a9657947d578edd94a64ee9ded26f7)

Personally, I would limit the use case for B3603 to driving static loads (like LEDs). If the design were less questionable it would be a steal for building automated test systems. The way it is, I wouldn't connect anything to it that's not dispensable.

There is a different model of the power supply board, the [B3606][B3603_4], rated "6A" (whatever that means), but I don't have access to the schematics.

[B3603_1]: https://hackaday.io/project/4362-power-supply-b3603-alternative-firmware
[B3603_2]: https://github.com/baruch/b3603
[B3603_3]: http://www.eevblog.com/forum/reviews/b3603-dcdc-buck-converter-mini-review-and-how-the-set-key-could-be-fatal/
[B3603_4]: http://www.aliexpress.com/wholesale?minPrice=&maxPrice=&isBigSale=n&isFreeShip=y&isOnSale=n&isFavorite=n&isRtl=n&isLocalReturn=n&isMobileExclusive=n&shipCountry=de&shipFromCountry=&shipCompanies=&SearchText=B3606&CatId=0&g=y&initiative_id=SB_20160628100610&needQuery=y
[B3603_5]: http://www.onsemi.com/pub_link/Collateral/LM2596-D.PDF

## Other Devices

Electronic thermostat units from [SmartClima][] are often built around a STM8 µC:

* [XH-W1401 thermostat](https://www.aliexpress.com/item/DC12V-thermostat-Intelligent-digital-thermostat-temperature-controller-With-NTC-sensor-W1401-led-display/32566046529.html) 3*2 digits LED, 2 LEDs 4 keys, buzzer, STM8S003F3P6 (I ordered one of these)
* [XH-W3001 thermostat](https://www.aliexpress.com/item/XH-W3001-digital-thermostat-temperature-switch-microcomputer-temperature-controller-temperature-control-switch-temperature-contr/32759153318.html) 3 digits LED, 2 keys, complete with box, maybe with "220V" power supply, STM8S003F3P6
* [XH-W3002 thermostat](https://www.aliexpress.com/item/XH-W3001-digital-thermostat-temperature-switch-microcomputer-temperature-controller-temperature-control-switch-temperature-contr/32759153318.html) 3 digits LED, 2 keys, complete with box, STM8S003F3P6


There are many other more or less cheap devices available that *might be* based on STM8S µCs, here are a few: 

* [STM8S103 one way relay module ][O4], all µC pins available on headers 
* [STM8S003F3 4 Digit digital timing module][O1]
* [3 Digit digital timing module][O3]
* [0.36inch 4 Digit Digital Panel Voltmeter 0-33V][O2], see [Hacking a cheap voltmeter](http://www.ba0sh1.com/2013/07/26/hacking-a-cheap-led-voltmeter/)
* [3 Digit digital volt meter][O5] (search: STM8S003 LED)

However, please be aware that some vendors might use a popular label, like STM8S003, to make their stuff look more attractive. In some cases the device you receive might not have the same design as what somebody described on the Web.

[O1]: http://www.aliexpress.com/item/STM8S003F3-Digital-Timing-Module-Timer-Module-with-Display-for-Arduino-Raspberry/32434946475.html?spm=2114.01010208.3.2.nnhAnd&ws_ab_test=searchweb201556_10,searchweb201602_4_10037_10017_507_10032_401,searchweb201603_9&btsid=adac558f-2a64-4f30-b33e-597351ab0904
[O2]: http://www.aliexpress.com/item/Free-Shipping-0-36inch-4-Digit-Digital-Panel-Voltmeter-0-33V-Red-LED-Voltmeter/986850695.html?spm=2114.01010208.3.240.c07rMY&ws_ab_test=searchweb201556_10,searchweb201602_4_10037_10017_507_10032_401,searchweb201603_9&btsid=a5a52d5f-4554-48a5-823a-c81ed72a22ce
[O3]: http://www.aliexpress.com/item/1pcs-LED-Display-DC-12V-Digital-Delay-Timer-Control-Switch-Module-PLC-Automation-Wholesale/32581650449.html?spm=2114.01010208.3.18.7mfACO&ws_ab_test=searchweb201556_10,searchweb201602_4_10037_10017_507_10032_401,searchweb201603_9&btsid=fd8e177f-9fdd-4a06-a52a-38a20fdd6d85
[O4]: http://www.aliexpress.com/item/STM8S103-one-way-relay-module-delay-relay-module-two-development/32477605318.html?spm=2114.01010208.3.88.bl41Xw&ws_ab_test=searchweb201556_8,searchweb201602_4_10037_10017_507_10032,searchweb201603_1&btsid=35a87aea-e76b-46d3-ab5e-1b3d29412428
[O5]: http://www.aliexpress.com/item/STM8S003-With-reverse-connection-protection-Led-Digital-Voltmeter-head/32609007605.html?spm=2114.01010208.3.9.L4MkhT&ws_ab_test=searchweb201556_0,searchweb201602_3_10037_10017_405_507_10033_10032,searchweb201603_3&btsid=6dced02e-de1d-4edc-bc91-a39bf9d84bcb
[SmartClima]: http://www.smartclima.com/temperature-control-devices.htm