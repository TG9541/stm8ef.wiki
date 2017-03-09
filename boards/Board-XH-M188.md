## XH-M188 "Power supply"

The [XH-M188][XH-M188-1] is a cheap regulated power supply advertised as "XH-M188 numerical control voltage regulation module", and rated "0-12V 1.5A 18W".

![XH-M188](https://ae01.alicdn.com/kf/HTB17CvqOVXXXXXJXFXXq6xXFXXXW/XH-M188-numerical-control-voltage-regulation-module-key-press-control-output-voltage-regulation-module-0V-adjust.jpg_640x640.jpg)

The module has the following features:

* STM8S003F3P6 (8K Flash, 1K RAM, 128 bytes EEPROM), 5V operation, no crystal
* 4 Pin SWIM interface (unpopulated), PD1/SWIM shared with 7S-A
* UI: 3 keys, 3 digit LED display
* TIP142 Darlington transistor for output
* output voltage set-point by 4.5 kHz PWM with PC6/TIM1_CH1
* L7805 5V regulator for "reference voltage"

I did a quick check:

* the "numerical control" is limited to setting the PWM duty-cycle with "+" and "-" key
* there is no digital feedback loop (analog control with LM358 and TIP142)
* the display value represents "duty cycle * X"
* the output voltage can be adjusted with the help of a trimmer potentiometer
* the LED multiplex clock is about 16 PWM cycles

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
