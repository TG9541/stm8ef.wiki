### LED & Pushbutton Character I/O

The 3 digit 7S-LED display and the 3 keys of the W1209 are fully supported by STM8 eForth [vectored I/O](https://github.com/TG9541/stm8ef/releases/tag/v2.2.2):

* the I/O word `E7S` sends an ASCII char to the LED pattern buffer, and on the lower level the word `P7S` can be used to display an 8bit LED pattern:
  
```
\ display 0º on the 7S-LED display (48 is ASCII for "0")
48 E7S $63 P7S
```
* Using vectored I/O it's possible to redirect console I/O to the 7S-LED display:
```
' E7S 'EMIT !
```
However, the 3 digits are just enough for showing ` ok` (the `EMIT` vector can be restored with `' TX! 'EMIT !`). 

On supported boards with 7S-LED displays (e.g. W1209, W1219, or W1401) the [background task](https://github.com/TG9541/stm8ef/wiki/STM8-eForth-Background-Task) displays data on the 7S-LED display: `E7S` is used through vectored I/O. 

This makes displaying measured data very simple:

```
\ display the ticker value
: showtimer ( -- ) 
  TIM U. 
;  
' showtimer BG !
```

In a background task the `?KEY` vector is assigned to `?KEYB` for reading board keys in the same way as `?RX` does in the foreground task for reading characters from the serial interface. 

On a lower level, the word `BKEY` reads the board pushbuttons as a bit-field (with *'set'=1*, *'+'=2*, and *'-'=4*).

`?KEYB` does a simple translation of the key bit-field value to the characters 'A' to 'G' (with *'set' to A*, *'+' to B*, and *'-' to D*, the translation is defined by `BKEYCHAR` in `boardcore.inc`). `?KEYB` does key repetition by default.

The 3 keys are mapped as follows:

Key|?KEYB|BKEY
-|-|-
"SET"|"A" (0x41)|0x01
"+"|"B" (0x42)|0x02
"-"|"D" (0x44)|0x04

Pressing multiple keys leads to an ASCII code corresponding to the value of the bit-field (e.g. "SET" and "-" result in the code 0x45 (ASCII "E").