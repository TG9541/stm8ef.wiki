# Compile to Flash Memory

A Forth on a PC keeps the dictionary (the repository of compiled Forth code) in RAM where data can be written at any time. 

The original eForth takes advantage of that in the following the way:
* the dictionary headers can be modified (`COMPILE-ONLY`, `IMMEDIATE`)
* the branch target of "structure words" (e.g. `IF`) is written by the "closing structure word" (e.g. `THEN`) to a memory location stored on the stack
* eForth `VARIABLE` provides in-line RAM memory in the dictionary (no particular memory management is required)
* the eForth interpreter `EVAL` uses `PACK$` through `TOKEN`. Hereby words from the input stream are copied to the `head` of the dictionary for address look-up (this is nifty but it assumes that the dictionary is in RAM)
* the `PAD` RAM area for formatted character is defined relative to `head` (which assumes that the dictionary is in RAM)

Small embedded devices store the Forth dictionary in the ROM memory. Many low-end µCs are based on "Harvard architecture" (e.g. PIC16, MCS51, or AVR), and hence directly running machine code from RAM isn't possible. STM8 uses a modified Harvard architecture: an internal bus bridge creates a unified address space which makes it behave like a  "von Neumann" system, and running code from the data memory works with a minor speed penalty.

Dr. C.H. Ting's original STM8EF used RAM to store user defined words where new Forth words don't "survive" the next a power-cycle. However, the STM8 bus bridge makes it possible to write directly to Flash memory: the IAP (In Application Programming) feature stalls the CPU while erase and write operations are performed automatically.

The improved STM8EF implements a mode for compiling Forth words to Flash memory using the STM8 IAP feature, the `NVM` mode. It's possible to switch between the modes `RAM` (temporary words) and `NVM` (words stored permanently). 

STM8EF maintains two different instances of `CP` (context pointer). When changing modes, STM8EF swaps the active `CP`, but the dictionary is maintained in a single list. Words added in `RAM` mode can be very useful as a scratch pad, e.g. for defining temporary `immediate` words, for [[alias words|STM8 eForth Alias Words]], or for unit testing.

## Forth VARIABLE in NVM mode

In eForth, variables consist of a word in the dictionary, which use the word `DOVAR` in the "code field", and at least one RAM cell in the "parameter field". The role of DOVAR is to put the address of the "parameter field" (the first RAM cell after `DOVAR`) on the data stack, and then return to the calling word. In `NVM` mode the parameter field of a defined word is also in the Flash memory (which makes it a constant).

From STM8EF release v2.2.8 on, there is an extra level of indirection for a VARIABLE in a ROM (in `NVM` mode `DOVAR` is replaced by `DOVAR@`). A managed RAM pool (assigned in `COLD`) makes the feature transparent to the user (it "just works"). 

Arrays in RAM are also supported, e.g.:

```
: CELLS ( n -- 2*n )  2* ;  \ number of Forth Cells to number of bytes

NVM
VARIABLE abc 9 CELLS ALLOT
RAM

abc 10 cells $55 FILL
```

The word `cells` is a helper word for using the `CELLS` idiom for address calculations.`NVM` changes to Flash mode, `VARIABLE` and `ALLOT` define the variable word `abc` and transparently allocate `(1+9)` cells (20 bytes) of RAM storage. `RAM` switches back to RAM mode. The array (in RAM) represented by the word `abc` is filled bytewise with the value 0xFF. The variable `abc` "survives" a reset, but the memory it points to is volatile (RAM).

The following programming workflow is assumed:

1. start a session by flashing the µC, or by typing `COLD` or `RESET`
2. optionally write some test code in `RAM` mode, define and use temporary `RAM` mode helper words, or [define startup words](https://github.com/TG9541/stm8ef/wiki/STM8S-eForth-Programming#defining-start-up-code)
3. optionally run `COLD` to readjust the RAM pool
4. run `NVM` to define words or variables in Flash memory
5. run `RAM` to make pointers to the newly defined words, and also to variable RAM allocation persistent
6. return to 2. (test your code, preferably automated), to 3. (`COLD`) to renew the RAM pool, or to 4. (write more persistent code)

If you need to reserve more than 32 bytes of memory, it's advisable to cycle through the steps 3 to 6 before you write to any variable that uses RAM outside the 32 byte pool area.

Requirements, assumptions and technical details of the feature are described in [issue #16](https://github.com/TG9541/stm8ef/issues/16).

The STM8S also offers EEPROM memory (128 bytes up to 2 KiB depending on the variant) which can be used for storing data. There are currently no plans to automate EEPROM memory allocation (for parameters in EEPROM automatic allocation is problematic, since in most cases EEPROM addresses need to stay the same when extending a program).

## Creating Autostart Forth Applications

Thanks to the STM8 IAP feature, in `NVM` it's possible to write to random Flash memory addressed. This means that also constants (e.g. the startup code vector) can be modified. As an example, the following code snippet demonstrates how to define a new greeting word, and set it as the start word in persistent memory.

```
NVM
: mystart ( -- )
  CR 3 FOR 
    R@ . NEXT 
  CR ." Hi!" CR ;
' mystart 'BOOT !
RAM
```

`NVM` unlocks Flash memory IAP write access, and makes `here` point to the top of the dictionary in the non-volatile memory. `mystart` implements a new start-up word (it counts down from 3 to 0, and prints some text). `'` (tick) retrieves the address of the code of `mystart`, `'BOOT` gets the address of the startup word pointer, and `!` stores the address of the startup word. `RAM` than switches back to volatile memory mode, and it thereby stores the dictionary pointers permanently, and locks the Flash memory.

When you run `COLD` (or the board is powered-cycled) the new start-up code prints the following:
 
```
COLD
 3 2 1 0
Hi!
```

With a startup word it's also possible to initialize an application, e.g. for starting the background task. Here is a very simple example, that shows a running counter on the 3 digit 7S-LED display of a W1209:

```
NVM
: show ( -- )
  TIM U. ;
: startup ( -- )
  [ ' show ] LITERAL BG ! CR ;
' startup 'BOOT !
RAM
```

The example first sets `NVM` mode, then defines `show` to print the value of the background ticker `TIM` (by default, character output like `.` in background tasks go to the board UI, e.g. LED display and pushbuttons). The definition of the word `startup` uses `[` and `]` to change to the interpreter, put the address of `show` on the data stack, and insert it into the compiled code with `LITERAL`. `BG` gets the address of the background task pointer to which the literal value from the stack is stored with `!`. `RAM` stores pointers to Flash memory, and then changes the operating mode back to RAM. After the next reset, the background tasks starts running before control is given to the user.

## Resetting the NVM to default

The word `RESET` provides a reset to default feature for the vocabulary in NVM and RAM. It also resets the `'BOOT` vector and other initialization values.

## Technical background of Compile to Flash

Normally, new words are added to the head of the dictionary (a linked list). However, new words can be added in NVM or RAM modes, and linking words in NVM with words in RAM obviously breaks the link as soon as device is switched off. 

Many Forth implementations have more than one dictionary. eForth was designed as an easily portable minimal Forth, and parts of the code for maintaining multiple dictionaries was removed (along with multi-user features).

The solution here is to add new words in RAM to the head of the list, while words in Flash get inserted just in front of the first word in RAM. 

With the word `NVM` the Flash memory is unlocked, and the CP (head of list) is set to NVM in compiler mode (after `:` or `]`), and to RAM in interpreter mode after `;` or `[`). The vocabulary in RAM is hidden in compiler mode, and visible in interpreter mode. The word `RAM` stores the pointers to the last word (LAST), and to the *head of list* to the initialization table in Flash memory. It then changes the *head of list* pointer to RAM.

Most of the functionality relies on the words `HERE`, `CONTEXT`, and `OVERT`, which observe the modes NVM and RAM, as well as the modes compiler and interpreter.

In `CREATE`, temporarily switching to `] ... [` is necessary. This is possible because `VARIABLE` and `CREATE` can't be used in compiler mode.

In `,`, `C,`, and `$,"` the default `CP` is used instead of the "INTERPRETER - COMPILER" mode dependent word `HERE` (this means in NVM mode they write to the Flash ROM, and to RAM otherwise). 

## Limitations of Compile to Flash

One of the problems with this approach is that the number of write cycles to Flash memory is limited. However, the 100 write cycles mentioned in the data sheet only concern the guaranteed 20 years data retention at 55°C ambient temperature. At room temperature, writing 1000 or 10000 times is likely to work for a development device (which can be replaced if it fails). In the future the concept can be extended to using EEPROM for memory cells with frequent write operations.

However, the main "stress factor" has been mitigated: temporary storage for the interpreter is always in RAM, even in `NVM` mode. Please note that there are some edge cases where this trade-off may cause problems (e.g. when using `,` in a colon definition). It's recommended to file an issue to discuss workarounds or improvements.  

## Example Session with NVM

The following session demonstrates the behavior of the modes RAM and NVM:

```
stm8eForth v2.1
: wram ; ( compile a dummy word to RAM ) ok
WORDS
 wram RAM NVM NVM? ADC@ ADC! OUT! LOCKF ULOCKF LOCK ULOCK 2C@ 2C! BSR 0= WORDS .S DUMP VARIABLE CREATE IMMEDIATE : CALL, ] ; ." $" ABORT" AFT REPEAT WHILE AHEAD ELSE THEN IF AGAIN UNTIL BEGIN I NEXT FOR $," LITERAL COMPILE [COMPILE] C, , ALLOT ' [ \ ( .( ? . U. U.R .R ."| $"| do$ CR TYPE SPACES SPACE NUF? KEY DECIMAL HEX ERASE FILL CMOVE @EXECUTE HERE 2@ 2! +! PICK 2/ 1- 1+ 2* 2- 2+ */ */MOD M* * UM* / MOD /MOD M/MOD UM/MOD WITHIN MIN MAX < U< = ABS - DNEGATE NEGATE NOT + 2DUP 2DROP ROT ?DUP BG TIM -1 1 0 BL OUT BASE UM+ XOR OR AND 0< OVER SWAP DUP DROP >R R> C@ C! @ ! doVar EXIT EXECUTE branch ?branch next doLit EMIT ?KEY hi 'BOOT COLD ok
NVM ok
42 CREATE AttUQ , ( create constant ) ok
: tell AttUQ ? CR ; ok
: test wram ; wram?
( this definition failed because the vocabulary in RAM can't be used in mode compile! ) ok
WORDS
 wram tell AttUQ RAM NVM NVM? ADC@ ADC! OUT! LOCKF ULOCKF LOCK ULOCK 2C@ 2C! BSR 0= WORDS .S DUMP VARIABLE CREATE IMMEDIATE : CALL, ] ; ." $" ABORT" AFT REPEAT WHILE AHEAD ELSE THEN IF AGAIN UNTIL BEGIN I NEXT FOR $," LITERAL COMPILE [COMPILE] C, , ALLOT ' [ \ ( .( ? . U. U.R .R ."| $"| do$ CR TYPE SPACES SPACE NUF? KEY DECIMAL HEX ERASE FILL CMOVE @EXECUTE HERE 2@ 2! +! PICK 2/ 1- 1+ 2* 2- 2+ */ */MOD M* * UM* / MOD /MOD M/MOD UM/MOD WITHIN MIN MAX < U< = ABS - DNEGATE NEGATE NOT + 2DUP 2DROP ROT ?DUP BG TIM -1 1 0 BL OUT BASE UM+ XOR OR AND 0< OVER SWAP DUP DROP >R R> C@ C! @ ! doVar EXIT EXECUTE branch ?branch next doLit EMIT ?KEY hi 'BOOT COLD ok
( note that wram is listed before tell and AttUQ! ) ok
RAM ok
COLD
stm8eForth v2.1
WORDS ok
 tell AttUQ RAM NVM NVM? ADC@ ADC! OUT! LOCKF ULOCKF LOCK ULOCK 2C@ 2C! BSR 0= WORDS .S DUMP VARIABLE CREATE IMMEDIATE : CALL, ] ; ." $" ABORT" AFT REPEAT WHILE AHEAD ELSE THEN IF AGAIN UNTIL BEGIN I NEXT FOR $," LITERAL COMPILE [COMPILE] C, , ALLOT ' [ \ ( .( ? . U. U.R .R ."| $"| do$ CR TYPE SPACES SPACE NUF? KEY DECIMAL HEX ERASE FILL CMOVE @EXECUTE HERE 2@ 2! +! PICK 2/ 1- 1+ 2* 2- 2+ */ */MOD M* * UM* / MOD /MOD M/MOD UM/MOD WITHIN MIN MAX < U< = ABS - DNEGATE NEGATE NOT + 2DUP 2DROP ROT ?DUP BG TIM -1 1 0 BL OUT BASE UM+ XOR OR AND 0< OVER SWAP DUP DROP >R R> C@ C! @ ! doVar EXIT EXECUTE branch ?branch next doLit EMIT ?KEY hi 'BOOT COLD ok
( note that wram is gone )
tell
42 ok
```