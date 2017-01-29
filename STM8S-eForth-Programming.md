# Practical STM8S eForth Programming

This page covers practical eForth programming of STM8S µCs with STM8EF as a self-contained programming environment. It's assumed that STM8EF has already been programmed to the µC, e.g. using an ST-LINK adapter and [STM8FLASH](https://github.com/TG9541/stm8ef/wiki/STM8S-Programming#stm8flash). 

## Transferring Forth Code

STM8EF is an interactive programming environment with permanent program storage, but the µC doesn't contain enough memory for storage of source code. Hence it makes little sense to have a editor for Forth screens in it. The only storage eForth has for source code is a 80 bytes line buffer, and backspace `^h` is the only editing action. 

Instead, source code should be stored on a host computer, and transferred to the µC line-by-line (e.g. with the help of [ascii-xfr](https://linux.die.net/man/1/ascii-xfr)).

For transferring programs (or interpreted sequences), STM8EF can be switched to `FILE` mode which basically replaces the ` OK` prompt by a "pace character" (ASCII `VT` - a serial ASCII transfer program can use this to synchronize with the compilation progress). After the transfer, the word `HAND` can be used to switch back to interactive mode.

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

### Reading an Analog Port

The STM8S003F3 and STM8S103F3 both have 5 usable multiplexed ADC channels (AIN2 to AIN6). The words `ADC!` and `ADC@` provide access to the STM8 ADC. 

The following example shows how to read AIN3, which is an alternative function of PD2:

```
FILE
: conv ADC! ADC@ ;
HAND ok
3 conv . 771 ok
```
`ADC!` selects a channel for conversion, `ADC@` starts the conversion and  gets the result. The example declares the word `conv` to combine both actions. Please note that the conversion time of `ADC@` is longer after selecting a different channel with `ADC!`.

Also note that AIN5 and AIN6 are an alternative function of the ports PD5 and PD6 which are also used for RS232 TxD and RxD. The phrase `6 ADC!` switches PD6 to analog mode (AIN6) while detaching the UART (RxD). The eForth system will appear to be hanging (the phrase `6 ADC! ADC@ 0 ADC! .` will show a 10bit analog read-out of the RxD level). 

### Setting Board Outputs

The STM8SEF board support provides the word `OUT!` for setting the binary state of up to 8 relays, LEDs or other digital output devices (new board support packages should extend provide a new mapping).

The following example blinks `Relay 1` of a [C0135 STM8S103 Relay Control Board](https://github.com/TG9541/stm8ef/wiki/STM8S-Value-Line-Gadgets#c0135-stm8s103-relay-control-board), the relay of a [W1209 thermostat](https://github.com/TG9541/stm8ef/wiki/STM8S-Value-Line-Gadgets#w1209-thermostat-board) or the status LED of a [STM8S103F3P6 Breakout Board](https://github.com/TG9541/stm8ef/wiki/STM8S-Value-Line-Gadgets#stm8s103f3p6-breakout-board) with a frequency of about 0.75 Hz ( 1/(128 * 5 msec) ):


```
FILE
: task TIM 128 AND IF 1 ELSE 0 THEN OUT! ;
' task BG !
HAND
```

If independent control of virtual output ports is required, the control task should be structured in a more modular way:

```
FILE
: out1 ( -- n ) 1 ; 
: setout ( t n - - ) OUT C@ ROT IF OR ELSE SWAP NOT AND THEN OUT! ; 
: pulse ( -- t ) 128 DUP TIM AND = ;
: task ( -- ) pulse out1 setout ;
' task BG !
HAND
```

The word `out1` defines the bit value for the first output (the bit value of C0135 `Relay 4` would be 16). `setout` sets or resets the bit with value `n` of the output register `OUT` based on the status of the boolean `t` on the stack. `pulse` returns the value of bit 7 of the background ticker `TIM` as a boolean. `task` sets bit out1 of the output register according to the value of `pulse`. Finally `' task BG !` sets `task` as the background routine to make the output `out1` blink.

If STM8EF was built with the option `WORDS_EXTRAMEM` for setting individual bits in a byte the word `B! ( t a b -- )` is provided (`t` is a boolean to select `BSET` or `BRES`, `a` is a byte address, and `b` the bit number `0` .. `7`). could have been

`B!` use the STM8 instructions `BSET` and `BRES` which set or reset bits in STM8 memory locations as an atomic operation. According to the datasheet this its required in some situations. With the help of `B!` the example above the words `out1` and `setout` can be written like this:

```
: out1 ( -- b ) 0 ; 
: setout ( t b - - ) OUT SWAP B! OUT C@ OUT! ; 
```

### Recursion in STM8 eForth

In Forth, it's assumed that if a word in the dictionary is overwritten by a new definition, the old definition can be used in the new definition. While this is great for incremental testing, quite obviously such a property should be used with great care in production code, if at all. The downside is that it's difficult to define recursive functions (which should also be used with care). Older Forth implementations used the word SMUDGE for allowing re-use of old definitions while recursion was easy. More recent implementations, like eForth, delay linking of new definitions until the execution of `;`. Re-defining words works without "smudging" but recursion requires some extra effort.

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

## Low-level Interrupts in Forth

STM8EF offers a background task which runs input-processing-output code with a constant rate. However, for working with certain STM8S peripherals low-level interrupts are required. 

For coding interrupts in Forth, a lightweight context switch was implemented where almost all aspects are under user control. The data stack is just 8 cells deep, but that should be sufficient for the use case (please read below).

Low level interrupt code depends on the following words:

* `SAVEC` to save the context
* `IRET` to restore the context and return from the interrupt
* `IVEC!` to set an interrupt vector (not in the binary)

As an example, the following code implements an AWU (Auto Wake Up) handler:

```
file
: IVEC!  ( a n -- )  2* 2* $800A + ! ;  \ patch STM8 interrupt vector n to handler a
nvm
: HALT ( -- )  [ $8E C, ] ; \ encodes STM8 `HALT RET` instructions
: awuint  ( % -- % ) SAVEC awu_csr1 c@ IRET ;  \ interrupt handler
: initawu  ( -- )  38 awu_apr c! 1 awu_tbr c! 16 awu_csr1 c! ;
' awuint 1 IVEC! \ patch interrupt vector 1 (AWU)
ram hand
initawu HALT \ test
```

The interrupt handler `awuint` first does a Forth VM context switch with `SAVEC`. Reading `awu_csr1` clears the AWU interrupt flag, and `IRET` restores the Forth VM context and returns to the interrupted code with the STM8 IRET instruction. It's not necessary to leave the stack balanced (otherwise `DROP` would be required). The word `IVEC!` stores the address of the hander to interrupt vector 1 (the AWU interrupt in Flash memory). Since `IVEC!` is only needed at "compile time" it can be compiled to RAM and isn't part of the Forth image.

The word `HALT` encodes the STM8 HALT instruction that shuts down the CPU clock until an interrupt occurs. When HALT is executed after running `initawu` the CPU almost immediately returns from HALT mode triggered by the Auto Wake Up interrupt. 

When writing interrupt handlers in Forth, the following practice is highly recommended:

* interrupts should only be used for low-level code, e.g. for using µC peripherals that require interrupts to work
* great care should be taken regarding data- and return stack use (5 levels deep should be sufficient)
* the code should be fast - if in doubt use pin-debugging with a scope or a simple logic analyzer for testing the timing
* only the data processing that's absolutely required for meeting the application's timing constraints should be performed. The rest should be done in a low-priority task (e.g. background)
* simplicity is important: high-level words, e.g, output string formatting, shouldn't be used
* when using character I/O potential side effects should be carefully assessed

The code above was tested with the `SWIMCOM` configuration, but if hardware register addresses are known it should work with configuration that provides the `NVM` option (e.g. `CORE`).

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

