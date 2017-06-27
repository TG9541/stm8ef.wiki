# Breakout Boards

There are many STM8S breakout boards available. The code in this repository contains some board configurations that work with most STM8S003, STM8S103, and STM8S105 boards. 

## Getting Started

For such a board, an STLink V2 programmer, a "TTL" serial interface, a $0.50 mini breadboard, and some patch cables, Chinese suppliers will charge you about $5.

Programmer|TTL-Serial-Interface|Breadboard|Patch Wires
-|-|-|-
![Programmer](https://ae01.alicdn.com/kf/HTB1QVvYRXXXXXa5XFXXq6xXFXXXP/ST-Link-V2-stlink-mini-STM8STM32-STLINK-simulator-download-programming-With-Cover.jpg_220x220.jpg)|![TTL-Serial](https://ae01.alicdn.com/kf/HTB1x__9OFXXXXc7XVXXq6xXFXXX6/-Free-Shipping-CH340-module-USB-to-TTL-CH340G-upgrade-download-a-small-wire-brush-plate.jpg_220x220.jpg)|![Breadboard](https://ae01.alicdn.com/kf/HTB1xKNCOVXXXXabXFXXq6xXFXXX3/10pcs-Mini-Black-Solderless-Prototype-Breadboard-170-Tie-points-Shield.jpg_220x220.jpg)|![Patch Wires](https://ae01.alicdn.com/kf/HTB1cBomRFXXXXczXFXXq6xXFXXXR/40PCS-Dupont-10CM-Male-To-Male-Jumper-Wire-Ribbon-Cable-for-Arduino.jpg_220x220.jpg)

For programming the binary follow the description on the [STM8S Programming](https://github.com/TG9541/stm8ef/wiki/STM8S-Programming#stm8flash-installation) page. Note that most likely [resetting the Flash protection](https://github.com/TG9541/stm8ef/wiki/STM8S-Programming#resetting-stm8s-devices-to-factory-defaults) is necessary. 

## STM8S103F3P6 Breakout Board

**TL;DR** (Quick start): download the latest [stm8ef-bin.x.x.x.zip](https://github.com/TG9541/stm8ef/releases), extract the `MINDEV.ihx` and program it to the breakout board with ST-LINK, connect a USB-TTL interface to PD5 and PD6, and start a terminal program at 9600,8,1,N.

[STM8S003F3][S003] and [STM8S103F3][S103] are essentially the same chip [with different specs](https://hackaday.io/project/16097-eforth-for-cheap-stm8s-value-line-gadgets/log/51498-whats-the-difference-between-stm8s003f3p-and-stm8s103f3p6), and a different amount of specified EEPROM.

For experimenting with STM8S003F3 peripherals a STM8S103F3 breakout board is a "must-have". The most frequently offered $0.65 boards have the following features:

* STM8S103F3P6 (8K Flash, 1K RAM, 640 bytes EEPROM), no crystal
* 4 Pin SWIM target interface (connects 1:1 to the ST-LINK SWIM connector) 
* a reset switch
* a Micro USB connector for power supply (with 3.3V regulator, and blue or red "power LED")
* red LED on port B5 for "blinking LED experiment"

![STM8S003F3P6 breakout](https://ae01.alicdn.com/kf/HTB1NfBaPVXXXXbcXpXXq6xXFXXX6/5pcs-lot-STM8S103F3P6-system-board-STM8S-STM8-development-board-minimum-core-board.jpg_220x220.jpg)

Note that for battery powered devices one might want to remove the 3.3V regulator, and the power LED. When supplying the power with an ST-LINK adapter only 3.3V can be used (otherwise the 3.3 V regulator on the backside of the board will overheat!). 

The MINDEV binary in the [binary release](https://github.com/TG9541/stm8ef/releases) bundle uses the regular UART port for communication: 

```
Pin	STM	Connect to
1	PD5	serial interface "TTL" RxD 
2	PD6	serial interface "TTL" TxD 
7	GND	serial interface "GND"
```

Alternatively the SWIMCOM image which provides half-duplex communication through STM8S003F3P6 pin17 (SWIM/PD1) can be used (see section [Other Target-Boards](https://github.com/TG9541/stm8ef/wiki/STM8S-Value-Line-Gadgets#other-target-boards)).

The LED is mapped to bit0 of the `OUT!` word. A simply "blinky" for the console might look like this:

```
\ Blinky using the background task
\ To stop it type 0 BG !
: blinky TIM $40 AND 0= OUT! ;
' blinky BG !
```

For building STM8 eForth for this target run `make BOARD=MINDEV`. Optionally, you can add FORTH words for GPIO addresses by setting `WORDS_HWREG = 1` in `MINDEV/globalconfig.h`.

### STM8S105K4T6 Breakout Board

STM8S Access Line breakout boards are available from about $1.70. They can be used as a cheap alternative to the STM8S105C6T6 based [STM8S Discovery board](http://www.st.com/en/evaluation-tools/stm8s-discovery.html), or when more memory or more I/O pins are needed than the STM8S103 provides.

The board shown below has the following features:

* [STM8S105K4T6][S105] (16K Flash, 2K RAM, 1K EEPROM)
* 8MHz crystal (or 16MHz HSI)
* 4 Pin SWIM target interface (connects 1:1 to the ST-LINK SWIM connector)
* serial interface via `PD5` and `PD6`  
* blue LED on `PE5` (low active)
* reset switch
* Micro USB connector for power supply (with 3.3V regulator, red "power LED")

![STM8S105K4](https://ae01.alicdn.com/kf/HTB1LiObPXXXXXXxXVXXq6xXFXXXY/Free-1pcs-STM8S-stm8s1-stm8s105-stm8s105k-stm8s105k4-development-board-core-board-stm8s105k4t6-system-board-minimum-system.jpg_220x220.jpg)

For building STM8 eForth for this target run `make BOARD=STM8S105K4`. Please note that as of release v2.2.10 the "FORTH words for GPIO addresses" feature (`WORDS_HWREG = 1`) isn't supported.

@barewires wrote about his experience with STM8EF on a similar STM8S105K4 breakout-board [here](http://forum.hobbycomponents.com/viewtopic.php?f=87&t=1576).  
