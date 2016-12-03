# Practical STM8S eForth Programming

This page covers practical eForth programming of STM8S µCs with STM8EF as a self-contained programming environment. It's assumed that STM8EF has already been programmed to the µC, e.g. using an ST-LINK adapter and [STM8FLASH](https://github.com/TG9541/stm8ef/wiki/STM8S-Programming#stm8flash). 

## Transferring Forth Code

STM8EF is an interactive programming environment with permanent program storage, but the µC doesn't contain enough memory for storage of source code. Hence it makes little sense to have a editor for Forth screens in it. 

Instead, source code should be stored on a host computer, and transferred to the µC line-by-line (e.g. with the help of [ascii-xfr](https://linux.die.net/man/1/ascii-xfr)).

For transferring programs, which can also incorporate interpreted sections, STM8EF can be switched to `FILE` mode, where the ` OK` prompt is replaced by a "pace character" (ASCII `VT`) allows a transfer tool to synchronize with the compilation.

After the transfer, `HAND` can be used to switch back to interactive mode.

The general pattern is this:

```
FILE
( lines 
  with instructions
  here )
HAND
```

The following [picocom](https://github.com/npat-efault/picocom) wrapper works for full-duplex and wired-or half-duplex with implicit echo (e.g. [[W1209|https://github.com/TG9541/stm8ef/wiki/STM8S-Value-Line-Gadgets#serial-communication-through-the-analog-header]]). It also sets a suitable line delay for programming [[Forth to NVM|STM8S eForth Compile to Flash]] without handshake:

```
#!/bin/sh
#    "$@" --imap lfcrlf --emap crcrlf --omap delbs \
exec picocom \
    --send-cmd="ascii-xfr -s -c10 -l500" \
    "$@" --imap igncr,lfcrlf --omap delbs \
    /dev/ttyUSB0
```

## General Sample STM8S Forth Code

### Recursion in STM8 eForth

In Forth, it's assumed that if a word in the dictionary is overwritten by a new definition, the old definition can be used in the new definition. While this is great for incremental testing, quite obviously such a property should be used with great care in production code, if at all. The downside is that it's difficult to define recursive functions (which should also be used with care). Older Forth implementations used the word SMUDGE for allowing re-use of old definitions while recursion was easy. More recent implementations, like eForth, delay linking of new definitions until the execution of `;`. This way, re-defining words works without "smudging" but recursion requires some extra effort.

The following example shows how to do recursion in eForth:
  
```
: RECURSE last @ NAME> CALL, ; IMMEDIATE
```

The word `RECURSE` takes advantage of the fact that `last` contains the address of the code field of the new word from the execution of `:` on. 

The `fibunacci` function demonstrates a recursive reference with `f(n-1)` and `f(n-2)`.

```
FILE
: fibunacci DUP 2 < IF DROP 1 ELSE DUP 2 - RECURSE SWAP 1 - RECURSE + THEN ;
: fibnums FOR I fibunacci U. NEXT ; 
HAND ok
​15 fibnums 987 610 377 233 144 89 55 34 21 13 8 5 3 2 1 1 ok
```
Of course, on a µC recursion should be used with care: on a STM8S, the 27199 calls of `23 fibunacci` (the maximum for 16bit arithmetics) execute in about 2.6s from RAM, or 2.3s from Flash. While that's no big problem for the stack this is a very long time for most embedded applications.

## W1209 Sample Forth Code

### W1209: UI with Keys and 7S-LED Display

The following program `ledmon` for the W1209 board is a minimal RAM monitor that runs in the background:

```
FILE NVM
( W1209 background memory monitor - keys: set:'A', +:'B', -:'D' )
: addr   ( -- a ) 0 ;
: inc   ( -- ) 1 addr +! ;
: dec   ( -- ) -1 addr +! ;
: cadr  ( -- )  DUP 66 = IF inc THEN 68 = IF dec THEN ;
: disp  ( -- ) addr BKEY IF ? ELSE  @ C@ . THEN ;
: ledmon  ( -- ) HEX ?KEY IF cadr ELSE disp THEN ;

( start word: initialization of ledmon background task )
: start   ( -- ) 
  128 addr !
  [ ' ledmon ] LITERAL BG ! ;
' start 'BOOT !
RAM HAND
```

When the program is transferred through the serial interface, `FILE` first switches to non-interactive mode, and `NVM` then activates [[IAP mode|STM8S eForth Compile to Flash]]). The words that compose `ledmon` are then compiled. The word `start` is the initialization code that sets `addr` to the initial RAM address for the monitor and starts the background task by setting `BG` to the address of `ledmon`. Finally, the address of `start` is used as the boot routine by storing it to the `'BOOT` vector.

### W1209: Switching between Sensor and RS232

The W1209 is a very cheap control board with one analogue input, one relay output, and basic UI elements. It's sufficient for many SISO (single input single output) control, monitoring or timer applications. The only problem is that the serial interface uses the same GPIO pin as the analog input. However, often it's sufficient to use the serial interface off-line (i.e. either the control application, or the diagnostics).

The following small program demonstrates such a use case:

```
( W1209 measures U with Q12.4 LPF U = adc + U - U/16 )

FILE NVM

: adc   ( -- n ) 6 ADC! ADC@ 7 ADC! ;
: U   ( -- a ) 0 ;
: lpf   ( n -- n ) U @ DUP 16 / - + DUP U ! ;      

: measure   ( -- ) adc lpf 16 / . ;

: start   ( -- )
   0 U !
   [ ' measure ] LITERAL BG !
   BEGIN
     ?KEY IF 13 = ELSE 0 THEN
   UNTIL
   0 BG ! ;
 
' start 'BOOT !

RAM HAND
```

The word `adc` reads ADC6 (and switches then to the non existent ADC7 to free up RxD), `U` is a symbol for address 0 in the scratch-pad RAM that serves as the state variable of an LPF (a Q12.4 fractional number, i.e. fixed point arithmetics), `lpf` is a 1st order low-pass-filter with k=1.0625. The word `measure` samples the ADC, applies the LPF, scales fixed point to integer, and displays the result with `.` (in a background task this goes to the 7S-LED display).

The initialization part in `start` resets the LPF state variable `U` and then sets `measure` as the background task. All the foreground task has to do is checking if ASCII CR (13) appears on the serial port (which indicates that the sensor has been exchanged by a serial terminal and someone has pressed the enter key). It exits the loop, stops the background task, and drops to the Forth prompt.

Finally, the interpreted phrase `' start 'BOOT !` sets the word `start` as the initialization routine, and `RAM` stores the dictionary pointers to Flash.

