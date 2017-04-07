# W1219 Thermostat module

The XH-W1219 (rarely W1219) mod is a thermostat board with 2x3 digits 7S-LED display (red and green). At a price of about $3.50 it's a bit more expensive than the W1401 board. STM8EF code that runs on an W1209 can be easily ported to the W1219 (The UI can use one of the two 3 digit 7S-LED displays).

The board has the following features:

* STM8S003F3P6
* 2x3 digit 7S-LED display with 74HC164 as segment driver, 
* 3 keys, 
* 1 LED, 
* relay (rated 20A/125VAC), 
* 10k NTC temperature sensor header

![XH-W1219-front](https://ae01.alicdn.com/kf/HTB1JzwWNVXXXXabapXXq6xXFXXXY/202454044/HTB1JzwWNVXXXXabapXXq6xXFXXXY.jpg?size=227310&height=947&width=750&hash=03005f735090d60ca238803ceab1ca3b)

## W1219 Board Support

As of release STM8EF v2.2.8, support for the W1219 is work-in-progress.

## W1219 Hardware Description

### Red and Green 3 Digit 7S-LED Displays

Common Anode type green display marked "YBSP820281 G".

```
Dig1r red.12 STM8S.17 PC7 47R
Dig2r red.9  STM8S.16 PC6 47R
Dig3r red.8  STM8S.15 PC5 47R
Dig1g grn.12 STM8S.14 PC4 470R
Dig2g grn.9  STM8S.13 PC3 470R
Dig3g grn.8  STM8S.12 PB4 470R
```
 
### 74HC164 and LED segments

```
1  DSA STM8.19 PD2
2  DSB-DSA
3  Q0 SegA
4  Q1 SegDP
5  Q2 SegD
6  Q3 SegE
7  GND
8  CP STM8.20 PD3
9  /MR (+VCC)
10 Q4 SegB
11 Q5 SegG
12 Q6 SegC
13 Q7 SegF
14 VCC
```

### STM8S003F3P6 Signals

```
Pin	STM	Connected to
1	PD4	blue LED (anode)	
2	PD5	AIN sensor header pin2
3	PD6	key "-"
4	NRST	
5	PA1	key "+"
6	PA2	key "set"
7	VSS	GND
8	Vcap	Cap
9	VDD	
10	PA3	R10-(R14-GND)-Q1 relay
11	PB5	
12	PB4	Dig6g grn.8  470R
13	PC3	Dig5g grn.9  470R
14	PC4	Dig4g grn.12 470R
15	PC5	Dig3r red.8  47R
16	PC6	Dig2r red.9  47R
17	PC7	Dig1r red.12 47R
18	PD1/SWIM
19	PD2     DSA-DSB 74HC164
20	PD3	CP 74HC164
```

