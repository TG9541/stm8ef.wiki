# W1209 thermostat board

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

## Serial communication through the analog header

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
 
## LED & pushbutton character I/O

For sending FORTH output to the 7-seg LED I implemented the I/O word `E7S` which sends an ASCII char to a 4 char LED pattern buffer. In `W1209/globconfig.inc` it's assigned to the background task. You can even redirect the console I/O to the 7-seg LED (e.g. with `' E7S 'EMIT !`, but the 3 digits are just enough for showing ` ok`). Character output in the background task uses `E7S` by default which makes writing programs that show e.g. measured data very simple. The word `P7S` is at a level lower as it puts an 8 bit LED pattern to the buffer (increasing bit values represent the segments `A` to `DP` in this order). Please note that the 7S-LED multiplex uses the 5ms background task cycle.

In a background task the `?KEY` vector is assigned to `?KEYB` for reading board keys in the same way as `?RX` does in the foreground task for reading characters from the serial interface. The `?KEYB` does a simple translation of the key bit-field value to the characters 'A' to 'G' (with *'set' to A*, *'+' to B*, and *'-' to D*, the translation can be configured in `BKEYCHAR`). There is key repetition by default. At the lowest level, the word `BKEY` reads the board pushbuttons bit-field (with *'set'=1*, *'+'=2*, and *'-'=4*).

## Analog & digital I/O

The words `ADC!` and `ADC@` control the analog inputs: using `ADC!` a channel can be selected, and with `ADC@` the selected channel can be converted, and read. 

The word `OUT!` puts a binary pattern to the outputs (the W1209 has just a relay). `1 OUT!` will activate the relay.

## W1209 example Forth code

[[STM8S eForth Programming]] contains examples for small interactive background tasks that use the W1209 I/O.
[SmartClima]: http://www.smartclima.com/temperature-control-devices.htm