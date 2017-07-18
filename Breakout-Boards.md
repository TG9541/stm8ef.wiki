The code in this repository, and the configurations **MINDEV** for STM8Sx03F3, and **STM8S105K4** for STM8Sx05 devices in the [binary releases](https://github.com/TG9541/stm8ef/releases) fit most breakout boards. It's easy to [make other configurations](https://github.com/TG9541/stm8ef#steps-for-creating-a-new-board-variant) (e.g. serial communication, I/O-support, Forth features). 

## Getting Started

When buying from Chinese suppliers, set aside $5 for a basic breakout board, an STLink V2 programmer, a "TTL" serial interface, a $0.65 mini breadboard, and some patch cables. Since delivery from China may take anywhere from 10 to 60 days local suppliers with own stock are also a good option.

You can also start with one of the supported [[STM8S Value Line Gadgets]], or with a matching STM8 Discovery board (which also provides an ST-LINK interface). An Arduino Uno board can double as a serial interface adapter.

Programmer|TTL-Serial-Interface|Breadboard|Patch Wires
-|-|-|-
![Programmer](https://ae01.alicdn.com/kf/HTB1QVvYRXXXXXa5XFXXq6xXFXXXP/ST-Link-V2-stlink-mini-STM8STM32-STLINK-simulator-download-programming-With-Cover.jpg_220x220.jpg)|![TTL-Serial](https://ae01.alicdn.com/kf/HTB1x__9OFXXXXc7XVXXq6xXFXXX6/-Free-Shipping-CH340-module-USB-to-TTL-CH340G-upgrade-download-a-small-wire-brush-plate.jpg_220x220.jpg)|![Breadboard](https://ae01.alicdn.com/kf/HTB1oZ52RpXXXXcsXVXXq6xXFXXXy/Quality-mini-bread-board-breadboard-8-5CM-x-5-5CM-400-holes.jpg_220x220.jpg)|![Patch Wires](https://ae01.alicdn.com/kf/HTB1TlUVOpXXXXcgXXXXq6xXFXXXj/40pcs-New-Dupont-Wire-Jumper-Cable-10cm-2-54mm-Male-Male-1P-For-Arduino-For-Raspberry.jpg_220x220.jpg)

* an STM8S103F3P6 breakout board (if not bundled with the board add some single row pin headers)
* a cheap USB ST-Link-V2 dongle ($2.00), or any STM8S/STM32 ST Discovery Board
* a USB to "TTL" RS232 dongle, e.g. a CH340 or a PL2303 clone ($0.60 to $0.75). The serial interface of an Arduino UNO board can be used, too.
* a solderless breadboard, e.g. 170 or 400 points ($0.40 to $1.00), and jumper wires ($0.70 to $1.10)
* For testing timing critical routines (e.g. interrupt driven communication) a [simple logic analyzer](http://sigrok.org/wiki/MCU123_Saleae_Logic_clone) (about $5.00) with [Sigrok](http://sigrok.org/wiki/Main_Page) can be very useful.

For programming the binary use the `Makefile` (e.g. `make BOARD=MINDEV flash`). For installing the programmer `stm8flash` follow the description on the [STM8S Programming](https://github.com/TG9541/stm8ef/wiki/STM8S-Programming#stm8flash-installation) page. Note that most likely [resetting the Flash protection](https://github.com/TG9541/stm8ef/wiki/STM8S-Programming#resetting-stm8s-devices-to-factory-defaults) is necessary. 

## STM8S103F3P6 Breakout Board

For experimenting with STM8S003F3 peripherals a STM8S103F3 breakout board is a "must-have". The common $0.65 boards provide the following features:

* [STM8S103F3P6][S103] (8K Flash, 1K RAM, 640 bytes EEPROM), no crystal
* 4 Pin SWIM target interface (connects 1:1 to the ST-LINK SWIM connector) 
* a reset switch
* a Micro USB connector for power supply (with 3.3V regulator, and blue or red "power LED")
* red LED on port B5 for "blinking LED experiment"

![STM8S003F3P6 breakout](https://ae01.alicdn.com/kf/HTB1NfBaPVXXXXbcXpXXq6xXFXXX6/5pcs-lot-STM8S103F3P6-system-board-STM8S-STM8-development-board-minimum-core-board.jpg_220x220.jpg)

#### Limitations

* for battery powered devices one might want to remove the 3.3V regulator, and the power LED. When supplying the power with an ST-LINK adapter only 3.3V can be used (otherwise the 3.3 V regulator on the backside of the board will overheat!). 

* when ports B4 and B5 are used as an I2C interface, the LED at B5 may have a negative impact on the bus performance.

#### Serial Interface

The `MINDEV` binary in the [binary release](https://github.com/TG9541/stm8ef/releases) bundle uses the UART port for communication: 


Pin STM8S103F3P6| Port |Connect to
-|-|-
2|PD5|serial interface "TTL" RxD 
3|PD6|serial interface "TTL" TxD 
7|GND|serial interface "GND"

Alternatively the SWIMCOM image which provides half-duplex communication through STM8S003F3P6 pin17 (SWIM/PD1) can be used (see section [Other Target-Boards](https://github.com/TG9541/stm8ef/wiki/STM8S-Value-Line-Gadgets#other-target-boards)).

#### Simple Demo

The LED is mapped to bit0 of the `OUT!` word. A simply "blinky" for the console might look like this:

```
\ Blinky using the background task
\ To stop it type 0 BG !
: blinky TIM $40 AND 0= OUT! ;
' blinky BG !
```

#### Building MINDEV

For building STM8 eForth for this target run `make BOARD=MINDEV`. Optionally, you can add FORTH words for GPIO addresses by setting `WORDS_HWREG = 1` in `MINDEV/globalconfig.h`.

### STM8S105K4T6 Breakout Board

STM8S Access Line breakout boards are available from about $1.70. They can be used as a cheap alternative to the STM8S105C6T6 based [STM8S Discovery board](http://www.st.com/en/evaluation-tools/stm8s-discovery.html), or when more memory or more I/O pins are needed than the STM8S103 provides.

The board shown below has the following features:

* [STM8S105K4T6][S105] (16K Flash, 2K RAM, 1K EEPROM)
* 8MHz crystal (or 16MHz HSI)
* 4 Pin SWIM target interface (connects 1:1 to the ST-LINK SWIM connector)
* serial interface via `PD5` and `PD6`  
* blue LED on `PE5` (low active, mapped to bit0 of `OUT!`) 
* reset switch
* Micro USB connector for power supply (with 3.3V regulator, red "power LED")

![STM8S105K4](https://ae01.alicdn.com/kf/HTB1LiObPXXXXXXxXVXXq6xXFXXXY/Free-1pcs-STM8S-stm8s1-stm8s105-stm8s105k-stm8s105k4-development-board-core-board-stm8s105k4t6-system-board-minimum-system.jpg_220x220.jpg)

@barewires wrote about his experience with STM8EF on a similar STM8S105K4 breakout-board [here](http://forum.hobbycomponents.com/viewtopic.php?f=87&t=1576).

#### Serial Interface

The `STM8S105K4` binary in the [binary release](https://github.com/TG9541/stm8ef/releases) bundle uses the UART port for communication:

Pin STM8S105K4|Port|Connect to
-|-|-
13|PD5|serial interface "TTL" RxD 
14|PD6|serial interface "TTL" TxD 
1|GND|serial interface "GND"

#### Building STM8S105K4

For building STM8 eForth for this target run `make BOARD=STM8S105K4`. Please note that as of release v2.2.10 the "FORTH words for GPIO addresses" feature (`WORDS_HWREG = 1`) isn't supported (if you need this please issue a feature request).

### Homemade Breakout Boards

Even with modest SMT soldering skills it's easy to make plain STM8S003F3 boards using standard TSSOP breakout PCBs (e.g. for experimenting with battery operation and power saving modes). At a quantity of 10, unit can be made with parts for about $0.35.

![Homemade STM8S003F3 Breakout](https://user-images.githubusercontent.com/5466977/28246358-8b02e86e-6a18-11e7-9375-c586723007c0.jpg)

The pads on the 1.27mm TSOP side can be cut in the middle, and used as pads for soldering the capacitors. Pin 8 can be removed from the pin header to prevent short-circuiting the internal supply voltage of the µC core (Vcap).

Pin TSOP | Pin STM8S003F3P6| circuit| component | note
-|-|-|-|-
17|4|NRST - VSS |100nF 0603| 0805 in photo
14|7| VSS | thin wire | 
13|8|VCAP - VSS | 1µF 0603|
12|9|VDD - VSS | 100nF 0603 | 0805 in photo

For the units in the photo the following components were used:

#| Component| lot of| $/piece
-|-|-|-
1|STM8S003F3P6|	10| 0.22
1|PCB TSSOP20|	10| 0.09
2| 100nF ceramics capacitor 0603| 100| 0.01
1| 1uF ceramics capacitor 0603| 100|	0.01
0.5| 40 pin 2.54mm header |10|0.03

#### Power Supply and ICP Programming

To program the `MINDEV` binary in the [binary release](https://github.com/TG9541/stm8ef/releases) bundle with an ST-LINK/V2 interface use the following pins: 

Pin STM8S003F3P6|Port|Connect to
-|-|-
4|NRST|ST-LINK/V2 NRST 
7|VSS|ST-LINK/V2 GND or 0V
9|VDD | ST-LINK/V2 5V or 2.9V to 5.5V 
18|PD1/SWIM|ST-LINK/V2 SWIM

#### Serial Interface

The `MINDEV` binary uses the UART port for communication 

Pin STM8S003F3P6|Port|Connect to
-|-|-
2|PD5|serial interface "TTL" RxD 
3|PD6|serial interface "TTL" TxD 
7|GND|serial interface "GND"

Special configurations can use any GPIO (or two GPIOs on the same port) as a serial interface.

[S003]: http://www.st.com/content/ccc/resource/technical/document/datasheet/42/5a/27/87/ac/5a/44/88/DM00024550.pdf/files/DM00024550.pdf/jcr:content/translations/en.DM00024550.pdf
[S103]: http://www.st.com/content/ccc/resource/technical/document/datasheet/ce/13/13/03/a9/a4/42/8f/CD00226640.pdf/files/CD00226640.pdf/jcr:content/translations/en.CD00226640.pdf
[S105]: http://www.st.com/content/ccc/resource/technical/document/datasheet/e1/a6/12/61/ea/f1/4b/b3/CD00200092.pdf/files/CD00200092.pdf/jcr:content/translations/en.CD00200092.pdf