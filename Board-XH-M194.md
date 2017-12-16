# "XH-M194 5-way Timer Relay Control Module"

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
```

## XH-194 design review
