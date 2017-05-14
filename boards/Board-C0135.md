# C0135 "STM8S103 Relay Control Board"

The C0135 is a RS485 I/O module, marketed as "Relay Module STM8S103", "Relay-Board 4", or "C0135". It offers 4 relays (NO, NC), 4 input terminals, and an RS485 interface. It's an interesting product at a price of sometimes below $8.00 but it also has some weak points (e.g. input terminals for unprotected 3.3V GPIOs). 

On the usual sourcing sites (e.g. AliExpress), search for ["Relay STM8S103"][C0135]. 
![C0135](https://ae01.alicdn.com/kf/HTB1B5y.JFXXXXaWXpXXq6xXFXXXc/High-Quality-5V-4-Channel-Relay-Module-STM8S103-Relay-Control-Board-Mini-System-Board.jpg_640x640.jpg)

The C0135 board has the following characteristics:

* STM8S103F3P6, SWIM interface (header pins to be retrofitted)
* 8MHz crystal (which can be replaced with 16MHz, but one can also use the HSI to get full performance)
* 3.3V internal supply voltage (not "5V" as in the product title!)
* Questionable inputs design (unprotected), two of them are usable as analog inputs
* RS485 interface (possibly MODBUS is supported in the firmware)
* RX/TX with 3.3V level on 4 pin header

The device came with an unprotected ROM, which is quite unusual. For getting started it's sufficient to flash the generic `BOARD_CORE` STM8EF, connect a CH340 to the RS232 header, and start a terminal session. Using the Forth console testing the circuits connected to GPIO ports is easy.

## C0135 Forth Support

The [binary release](https://github.com/TG9541/stm8ef/releases) contains an image for the C0135 with set of features optimized for embedded control tasks. The default configuration provides more than 3KiB of free Flash space. Special configurations provide up to 4.5KiB non volatile memory for applications.

If you're new to STM8S programming please refer to the [recommended tools](https://github.com/TG9541/stm8ef/wiki/STM8S-Value-Line-Gadgets#recommended-tools), and to the [getting started](https://github.com/TG9541/stm8ef/wiki/STM8S-Value-Line-Gadgets#stm8s103f3p6-breakout-board) section.
  
### Analog Inputs

The words `ADC!` and `ADC@` control the analog inputs: using `ADC!` a channel can be selected, and with `ADC@` the selected channel can be converted, and read. 

Input #|Terminal
-|-
4|IN1
3|IN2

The following code shows how to use analog inputs:   

```
\ define word to read from Ain6, the sensor header
: ain ADC! ADC@ ;
: ain1 4 ain ;
: ain2 3 ain ;

\ measure the open IN1, and print the result
ain1 . 646 ok
```

### Digital Outputs

The word `OUT!` puts a binary pattern to the outputs. The outputs are assigned as follows: 

OUT bit value|assigned to output
-|-
0x01|relay 1
0x02|relay 2
0x04|relay 3
0x08|relay 4
0x10|right LED 

Setting an output works by setting one or several bits, e.g.:

```
\ activate relay 1
$1 OUT!<enter> ok
\ activate relay 2 and the right LED 
$10 $2 OR OUT!<enter> ok

```

# Character I/O

The C0135 board doesn't have a 7S-LED display, but there is some support for character I/O nevertheless: the left key `S2` can be read through `BKEY` and `?KEYB` [like on other supported boards](https://github.com/TG9541/stm8ef/wiki/Board-W1209#led--pushbutton-character-io).

The following code rotates a bit pattern through the relays and the LED while the key `S2` is pressed using the key repetition feature:

```
FILE
VARIABLE bitval
: 5BitRol ( a -- ) \ rotate the lower 5 bits in variable "a" 
  DUP @ 2* DUP $20 AND IF $1 OR THEN $1F AND SWAP ! ;

: task ( -- ) \ background task for key demo
  ?KEY IF DROP bitval DUP 5BitRol @ OUT! THEN ;
' task BG !
5 bitval !
HAND
```

`5BitRot` rotates the lower 5 bits of the bit pattern in the cell (variable) represented by address `a`. `task` is designed as a background task that reads the board keys and executes code if a character is read (e.g. by pressing a key, or by holding the key). The conditional code rotates the bit pattern in `VARIABLE` bitval and stores the result to the output register with `OUT!`. `' task BG !` activates the background task by storing the address of `task` to the background task variable `BG`. `5 bitval !` stores a pattern with 2 active bits. 

Press `S2` to make some noise. It's noteworthy that the example above uses no more than 98 bytes. 

## C0135 Example Code: Simple Zone Control

The following code demonstrates a simple zone control with values read from Ain4 at terminal `IN1` (3.3V translates to `1023`).

```
FILE NVM
\ simple zone control with C0135 using IN1 and two relays
\ active LED indicates neutral zone 
\ e.g. heating relay1, cooling relay2 
: ain ADC! ADC@ ;
: ain1 4 ain ;

: control ( -- )
  ain1 DUP 400 < IF
    DROP 1       \ relay 1 e.g. "heating" 
  ELSE 
    600 < IF $10 \ LED 
    ELSE 2       \ relay 2 e.g. "cooling"
    THEN 
  THEN 
  OUT! ; 

\ start word: initialization of control background task
: start   ( -- ) 
  [ ' control ] LITERAL BG ! ;
' start 'BOOT !
RAM HAND

``` 
The word `control` switches either relay1, relay2, or the LED by comparing the input value with the constants `400` and `600`. The autostart behavior defined in `start` makes `control` run in the background.

Note that the compiled code in the example above fits in just 103 bytes. Embedded control "best practice" requires at least basic failure handling (cable break detection), scaling (e.g. using the [interpolation code](https://github.com/TG9541/stm8ef/wiki/Board-CN2596#code-for-power-supply-control) from the CN2596 page), and parameter handling. The complete code for such an application fits in less than 400 bytes, leaving plenty of space for features like data logging, or more advanced control algorithms.  

## Hardware Description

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
8   Vcap C
9   VDD	+3.3V  
10  PA3	Key "S2" (0:pressed) 
11  PB5	RS485 driver (DE-/RE)
12  PB4	Relay1 (0:on)
13  PC3	Relay2 (0:on)
14  PC4	Relay3 (0:on)
15  PC5	Relay4 (0:on)
16  PC6	IN4 (TIM1_CH1)
17  PC7	IN3 (TIM1_CH2)
18  PD1	SWIM on header J13.3
19  PD2	IN2 (AIN3, TIM2_CH3)
20  PD3	IN1 (AIN4, TIM2_CH2)
```

STM8EF now provides `C0135` board support (basically I/O words) in the [binary release](https://github.com/TG9541/stm8ef/releases). For compiling the code run `make BOARD=C0135 flash`.

## C0135 design review

Doing a design review with the engineer who made this board would be fun:

* The inputs are "Arduino grade", and it's not advisable to use them for applications where robustness is required. Unprotected port pins on screw terminals, and no 3.3V voltage output, calls for very careful use. If necessary, design your own protection circuit, and connected it with wires as short as possible. Even a simple header for the inputs (with 3.3V and GND) would have been a more appropriate choice for the advertised application. On the bright side, the inputs can be used for e.g. as fast counters, as PWM outputs, or two of them (IN1 and IN2) also as analog inputs.

* The PCB space for opto-coupled relay drivers is "waste": the transistor alone would have been sufficient, and the board space could have been used for basic input protection, or at least for a better placement µC power supply capacitors (the purpose of the 220 µF electrolytic capacitor in the µC supply is also unclear).

* The diode-OR for RxD from header J5.3, and the RS485 transceiver is almost pointless, since the RS485 driver is controlled by PB5. On the plus side, one can connect a "TTL" 5V RS232 interface with any risk of damaging the µC.

[C0135]: https://www.aliexpress.com/w/wholesale-Relay-STM8S103.html?SearchText=Relay+STM8S103