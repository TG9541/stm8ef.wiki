# W1209WK Thermostat module

The W1209WK is a thermostat module in a "voltmeter style" case for panel integration with 2x3 digits 7S-LED display (red and blue) and two pushbuttons at the front. Please note that the W1209WK doesn't have much in common with the W1209. At a price of about $3.10 it may be attractive for some applications - it depends.

The board has the following features:

* STM8S003F3P6, 5.0V 
* 2x3 digit 7S-LED display (red and blue)
* 2 keys on front panel
* piezo beeper
* relay (rated 5-15A/250VAC) with red indicator LED
* header for "10k NTC temperature sensor"

The unit consists of two stacked PCBs:
![W1209WK](https://cloud.githubusercontent.com/assets/5466977/25104578/2a46b322-23c1-11e7-9abb-5797f748ec9e.jpg)

## W1209WK Board Support

The board has some shortcomings (e.g. circuit-bending practices for LED driving, lack of accessible ports for communication). However, the possibility for support is considered.

### Analog Header

The analog input for NTC sensors has a somewhat unusual design: 

```
             .---||--GND
             |
5.0V-<-NTC->-*--10k--GND
             |
             .---1k--*--PD3 (STM8S003F3P.20)
                     |
                     .--(SegE x PA3,PB4,PB5,PD4,PD5,PD6)
``` 

Please note that `PD3` also controls segment E of the 7S-LED display, and that there is no sampling-buffer capacitor at `PD3` (the 1k resistor doesn't make it any better, but the [capacitance of the LEDs](http://www.edn.com/design/led/4368392/An-LED-s-intrinsic-capacitance-works-in-a-650-mV-LRC-circuit) might be enough to compensate it). 

Sampling will have to be synchronous to the 7S-LED MPX cycle while all the LEDs are off. Note that the original firmware used 7:1 multiplex with 1ms active time per LED column which leaves 1ms for reading analog values.

### Board Digital Outputs

The relay and the red LED are controlled by GPIO `PA2` with the usual TUN as a buffer for the relay.

**Note:** non of the W1209WK vendors makes any claims about the maximum voltage of the relay. Although it's rated 5-15A/250VAC no circuits with a higher voltage than rated as ELV ([Extra-Low-Voltage](https://en.wikipedia.org/wiki/Extra-low_voltage)) should ever be connected to the module! The width of the copper traces to the N/O relay contacts is about 4mm, which indicates a [current limit of about 8A](http://www.desmith.net/NMdS/Electronics/TraceWidth.html).

### Board Keys and Displays

The W1209WK has two keys, "SET" and "C/F". The keys switch GND to `PD1/SWIM` ("C/F") and `PC7` ("SET") with 5k1 resistors.

Most GPIOs (14 of them) are used for driving the LEDs (PA1 and PA2 are the only GPIOs not used for this). There are no current limiting resistors, and current limiting fully depends on the limits of the STM8S silicon. Long term damage due to electromigration or mechanical stress is to be expected because of this [circuit-bending](https://en.wikipedia.org/wiki/Circuit_bending) (adding some resistors would have been easy).

### Beeper

The beeper on the 2nd PCB is connected to `PA1` with a not-too-small capacitor (located in the 1st PCB). 

`PA1` emits a 500Hz square wave (duty cycle 1:1) to activate the beeper (which appears to be of the type "piezo passive").

### Serial Console

Getting a serial console is maybe possible using PD1/SWIM, which also controls a 7S-LED display anode (DP), and a the front panel key "C/F". However, [[Board-CN2596]] already showed that reliable operation of the serial interface requires at least two 7S-LED segments to be lit while the serial interface is active (otherwise simulated serial port interrupts may be triggered by column MPX).

Another option might be using the relay and the beeper output for TxD and RxD (untested). 

## W1209WK Hardware Description

```
  W1209WK 1st PCB, view on front side
  .------------------------------------------------------.
  |* VCC                    RED                        J3|    
I |* GND             ---    ---    ---   * Sens     +UB *|
C |* SWIM   ---     |   |  |   |  |   |  * VCC      GND *| 
P |* NRST  |SET|     ---    ---    ---   J4      RelBas *| 
  |         ---     |   |  |   |  |   |                  |
|  * Sens            ---    ---    ---                     |
|  * VCC             ---    ---    ---    * Beep           |
  |J1               |   |  |   |  |   |                J2|
  |         ---      ---    ---    ---    LED       GND *|
  |        |F/C|    |   |  |   |  |   |             +UB *|
  |         ---      ---    ---    ---    * VCC   RelLS *|
  |                        BLUE                    Beep *|
  '------------------------------------------------------'
```

### STM8S003F3P6 Signals

```
Pin	STM	Connected to
1	PD4	Dig1b
2	PD5	Dig2b
3	PD6	DIG3b
4	NRST	(ICP header pin 3)
5	PA1	beeper (C)
6	PA2	relay, red LED, 
7	VSS	(ICP pin2)
8	Vcap	Cap
9	VDD	(ICP pin1)
10	PA3	Dig1r
11	PB5	Dig2r
12	PB4	Dig3r
13	PC3	A
14	PC4     F
15	PC5     B
16	PC6     G
17	PC7     C, key "SET"
18 PD1/SWIM    DP, key "C/F", ICP pin3
19	PD2     D
20	PD3	E, Ain (sensor header)
```

### Red and Blue 3 Digit 7S-LED Displays

Common Cathode type red and blue displays are controlled by the STM8S003F3P6 without any current limiting resistors!

```
Dig1r red.12 STM8S.10 PA3
Dig2r red.9  STM8S.11 PB5
Dig3r red.8  STM8S.12 PB4
Dig1b blu.12 STM8S.3 PD6
Dig2b blu.9  STM8S.2 PD5
Dig3b blu.8  STM8S.1 PD4
```
