# Example Code and Projects

This page provides a list of STM8 eForth projects and demos. There is also some example code in the [[STM8 eForth Programming]] mini-tutorial and on other Wiki pages. Code examples are a source of inspiration, so please add your code to the list. The STM8 eForth project, by the way, encourages the use of permissive Open Source licenses, e.g., MIT, MPL or BSD.

## Projects

Projects contains work that provides some "real world features".

Note that the [W1209 data logging thermostat](https://github.com/TG9541/W1209) also is a showcase project that demonstrates the code density that can be achieved with embedded Forth.

Title|Author|Type|Hardware
-|-|-|-
[Solar Water Heating w/ W1209 NTC, nRF24 optional](https://gist.github.com/TG9541/f7f84c1e3cf8f9e7d9179a380e09fad4)|tg9541|project|MINDEV board, nRF24L01, [W1209 NTC](https://gist.github.com/TG9541/f7f84c1e3cf8f9e7d9179a380e09fad4#file-ntctheta), SSR
[W1209 data logging thermostat](https://github.com/TG9541/W1209)|tg9541|project, demo|W1209 with [modular-build](https://github.com/TG9541/stm8ef-modular-build)
[Morse Beacon](https://github.com/VK6TT/STM8ef-Beacon-with-Morse)|VK6TT|project|PLL
[STM8S connected to WiFi](https://github.com/hexagon5un/hackaday_esp-14_power_meter)|hexagon5un|project|ESP-14
[MODBUS Server](https://gist.github.com/TG9541/bbd0819ea46a3ffcfe73d52d15397c2d)|tg9541|library, demo|C0135, MINDEV STM8S001J3M3 board
[FM Broadcast Tx](https://github.com/VK6TT/QN8027-STM8-eForth)|VK6TT|project|STM8S003 driving a QN8027 FM stereo modulator
[UVLT01](https://github.com/Danya0x07/UVLT01)|Danya0x07|project|UV lamp with timer using an STM8S103, also on [Hack-a-Day](https://hackaday.io/project/181093-uvlt01)
  
## Libraries

This section contains building blocks for applications. @Eelkhoorn's [STM8 Peripherals](https://github.com/Eelkhoorn/stm8-peripherals-forth) library really is worth checking out. 

Note that an alternative version of the nRF24L01 library is [here](https://github.com/TG9541/stm8ef-nRF24L01).

Title|Author|Type|Hardware
-|-|-|-
[Stm8 peripherals](https://github.com/Eelkhoorn/stm8-peripherals-forth)|Eelkhoorn|library, demo|generic I/O, I2C, SDcard with FAT, RTC, nRF24L01+, SSD1306 (OLED display), STM8L and STM8S 
[LCD Character Displays](https://github.com/VK6TT/STM8-eForth-LCD-LIbrary)|VK6TT|project|Character LCD's e.g. 16 characters x 2 lines
[STM8S with Nokia 3110 LCD](https://github.com/TG9541/stm8ef/blob/9de5cd7ab4eda20e0e01952afe4969a04ce3ba37/lib/hw/pd8544.fs#L59)|tg9541|library|PD8544 LCD
[STM8 connected to nRF24L01+](https://github.com/VK6TT/stm8ef-nRF24L01-)|VK6TT|library|nRF24L01+
[GCODE interpreter in eForth](https://github.com/RigTig/RB3DP/blob/master/STM8EF/bp.f)|RigTig|library|generic
[Multiply a double by a double](https://github.com/VK6TT/STM8-eForth-Double-Double)|VK6TT|library|generic

## Mods

Mods are code that modify or enhance core features of the STM8 eForth kernel.

Title|Author|Type|Note
-|-|-|-
[VOC](https://github.com/TG9541/stm8ef/blob/master/lib/VOC)|M. Mahlow|mod|Namespace-like extension based on the `CURRENT` wordlist feature (more [here](https://github.com/TG9541/stm8ef/wiki/STM8-eForth-Word-List-Extensions))
[INTRX](https://gist.github.com/TG9541/a9772d6f180d15c5d548a2f58bc97bad)|tg9541|mod|Buffered UART receive for the Forth console

## Demos

Examples in docs, prove-of-concept code and solution snippets go here. Some of the demos are quite elaborate and can be used as starting points for projects (e.g. the CN2596 power supply or the W1209/HC-SR04 ultrasonic range meter).
 
Title|Author|Type|Hardware
-|-|-|-
[1-Wire primitives](https://gist.github.com/TG9541/fe63109242bf18a37853691197c2dd0b)|tg9541|demo|working 1-wire code for simple DS18S20 use cases
[1-Wire advanced](https://gist.github.com/TG9541/348abfae54c79f1c1c5a4f4ed0dcfdf5)|tg9541|demo|DS18S20 code by Brad J. Rodriguez for CamelForth wrapped for STM8 eForth. Includes an ROM Search implementation. 
[W1209 examples](https://github.com/TG9541/stm8ef/wiki/Board-W1209)|tg9541|demo|W1209
[W1209 ultrasonic sensor display](https://gist.github.com/TG9541/617c9c719eee3c9c2345d69a505491a7)|tg9541|demo|W1209, HC-SR04
[CN2596 power supply](https://github.com/TG9541/stm8ef/wiki/Board-CN2596)|tg9541|demo|CN2596
[STM8S103F3 RC servo control](https://gist.github.com/TG9541/321e58dd4c837bb3625d93bf845562f3)|tg9541|demo|generic, RC-servo
[C0135 pulse inputs](https://gist.github.com/TG9541/5f7bccde4553eb842e5537c49b1610f2)|tg9541|demo|C0135
[C0135 example](https://github.com/TG9541/stm8ef/wiki/Board-C0135)|tg9541|demo|C0135
[Compiler and Assembly](https://github.com/TG9541/stm8ef/wiki/STM8-eForth-Compiler-and-Assembly) |tg9541|docs|generic
[WS2812 with nominal timing](https://gist.github.com/TG9541/1761fa86b425a0c909b7bd1cc8017c2b)|tg9541|demo|PCB w/ 8xWS2812B, MINDEV
[Modular Build](https://github.com/TG9541/stm8ef-modular-build/tree/master/DEMO)|tg9541|demo|Complete board code with the modular-build approach
[XY-LPWM Demo](https://github.com/TG9541/XY-LPWM)|tg9541|demo, project|Complete modular-build code for a cheap PWM generator board with LCD
[STM8L RTC](https://gist.github.com/TG9541/0a71928f36e29ba92af34ec4312f2b25)|tg9541|demo|STM8L051F3: Experimenting with LSE, BEEP and RTC
[STM8L Low Power Console](https://gist.github.com/TG9541/61db6e1bdef35d10a7aa02e321d99aa6)|tg9541|demo|STM8L051F3: an illustrated guide a low power Forth console that explores features like pin-change interrupt
[STM8 I2C Master](https://gist.github.com/TG9541/5c3405320794d91ef8129734a4bfc880)|tg9541|demo|I2C Scanner and Master code for 24C64, DS1621 and SSD1306 using the `I2CMA` driver
[STM8S NEC-IR RC](https://gist.github.com/TG9541/40b811c3a611eb02ba9e3693f99222ac)|tg9541|demo|IR Remote Controlled for an RGBW LED Bulb with STM8 eForth
[STM8S103F3 Low Power](https://github.com/TG9541/stm8ef/issues/375#issuecomment-1185069421)|[VK6TT](https://github.com/VK6TT)|demo|Usage of the STM8S WUT for low-power operation 