# "XH-M194 5-way Timer Relay Control Module"

**Warning: so far there is no STM8 eForth support for this board:** it's work is in progress, but less-than-ideal hardware design reduced enthusiasm quite a bit. 

The board is advertised as "5-way" although it has 6 relay channels.

The XH-M194 board has the following characteristics:

* STM8S105S4T6, SWIM interface on 4 pin header (pins unpopulated)
* 5.0V internal supply voltage
* DS1302 RTC

## XH-M194 Forth Support

  
### Analog Inputs


### Digital Outputs

The word `OUT!` puts a binary pattern to the outputs. The outputs are assigned as follows: 

OUT bit value|assigned to output
-|-
0x01|relay 1
0x02|relay 2
0x04|relay 3
0x08|relay 4
0x10|relay 5
0x20|relay 6

# Character I/O


## Hardware Description

The STM8S105S4 pins are connected as follows:

```
Pin STM	Connected to
-------------------------------------
 1  NRST
 2  PA1        LED green R3 
 3  PA2        LED green R4
 4  VSSIO_1  I/O ground
 5  VSS      digital ground
 6  VCAP
 7  VDD      digital power supply
 8  VDDIO_1  I/O power supply
 9  PA4        LED green R5
10  PA5        LED green R6
11  PA6        DS1302 pin 7 SCLK
12  VDDA     analog power supply
13  VSSA     analog ground
14  PB7/AIN7   DS1302 pin 6 I/O
15  PB6/AIN6   DS1302 pin 5 CE
16  PB5/AIN5   key < [I2C_SDA]
17  PB4/AIN4   key ^ [I2C_SCL]
18  PB3/AIN3   key v
19  PB2/AIN2   key >
20  PB1/AIN1   <<
21  PB0/AIN0   >>
22  PE6/AIN9
23  PE5        LED green R2
24  PC1        LED green R1
25  PC2        LED red R6
26  PC3        LED red R5 
27  PC5        LED red R3
28  VSSIO_2  I/O ground
29  VDDIO_2  I/O power supply
30  PC6        LED red R2
31  PC7        LED red R1
32  PG0        LED red R4
33  PG1
34  PE2      I2C_SDA
35  PE1      I2C_SCL
36  PE0  
37  PD0 *      7S-E
38  PD1        SWIM 7S-COLON
39  PD2 *      7S-Z
40  PD3 *      7S-H
41  PD4 *      7S-T
42  PD5        74HC595-14-DS   s-in UART2_RX
43  PD6        74HC595-11-SHCP sclk UART2_TX
44  PD7        74HC595-12-STCP pclk TLI
```

74HC595
```
Symbol  Pin  Description
-------------------------------------
Q1       1   parallel data output
Q2       2 
Q3       3 
Q4       4 
Q5       5 
Q6       6
Q7       7
GND      8   ground (0 V)
Q7S      9   serial data output
MR      10   (VCC) master reset (active LOW)
SHCP    11 * 43 pull-up / shift register clock input
STCP    12 * 44 pull-up / storage register clock input
OE      13   GND / output enable input (active LOW)
DS      14 * 42 pull-up / serial data input
Q0      15   parallel data output
VCC     16   supply voltage
```

DS1302 Trickle-Charge Timekeeping Chip
```
Symbol  Pin  Description
-------------------------------------
VCC2     1
X1       2   xtal out
X2       3   xtal in
GND      4
CE       5 * 15 PB6 / chip enable
I/O      6 * 14 PB7 / serial in/out
SCLK     7 * 11 PA6 / clock in
VCC1     8   (rechargeable) battery 
```

## XH-194 design review
