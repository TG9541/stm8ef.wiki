# C0135 "STM8S103 Relay Control Board"

A "Nano PLC" of sorts, marketed as "Relay Module STM8S103" or "C0135", but otherwise unbranded. It offers 4 relays (NO, NC), 4 input terminals, and an RS485 interface. It's an interesting product for a price from $8.99, but of course, it also has shortcomings (like input terminals connected to unprotected 3.3V port pins!). On Aliexpress, the product search for ["5V 4 Channel Relay Module + STM8S103 relay control board mini system board"][C0135], or "STM8S103 relay". 
![C0135](https://ae01.alicdn.com/kf/HTB1B5y.JFXXXXaWXpXXq6xXFXXXc/High-Quality-5V-4-Channel-Relay-Module-STM8S103-Relay-Control-Board-Mini-System-Board.jpg_640x640.jpg)

The C0135 board has the following characteristics:

* STM8S103F3P6, SWIM interface (header pins to be retrofitted)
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

## C0135 design review

Doing a design review with the engineer who made this board would be fun, to say the least:

* Non-existing inputs protection (yes, there are unprotected port pins on screw terminals!), and the lack of 3.3V voltage supply on the terminals, call for very careful use. As the inputs are "Arduino grade", I wouldn't recommend using them for any application where a minimum of robustness and reliability are required. If necessary, design your own protection circuit, and connected it with wires as short as possible. Even a simple header for the inputs (with 3.3V and GND) would have been a better design choice. 

* The PCB space sacrificed for opto-coupled relay drivers is completely wasted. An NPN transistor, and a few resistors, like on the W1209, would have been sufficient. The additional board space could have been used for basic inputs protection circuitry, or at least for placing the ceramic Cs closer to the µC power supply (by the way, what's the purpose of a 220 µF electrolytic capacitor in the µC supply?). 

* The diode-OR for RxD from header J5.3, and the RS485 transceiver is almost pointless, since the RS485 driver is controlled by PB5. Like it is, one can't simply hook up a two channel RS232 analyzer for RX/TX. On the plus side, one can connect a "TTL" 5V RS232 interface without damaging the µC.

[C0135]: http://www.aliexpress.com/item/5V-4-Channel-Relay-Module-STM8S103-relay-control-board-mini-system-board/32556779401.html?spm=2114.01010208.3.2.PTDhgD&ws_ab_test=searchweb201556_8,searchweb201602_4_10037_10017_507_10032,searchweb201603_1&btsid=eae15211-74af-4329-9487-2e554ba287fd

## Binary for board C0135

A binary for this board is part of the normal [release](https://github.com/TG9541/stm8ef/releases). 