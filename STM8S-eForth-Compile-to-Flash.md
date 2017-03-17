# Compile to Flash

A Forth on a PC keeps the dictionary (the repository of compiled Forth code) in RAM. A Forth for embedded devices stores the core vocabulary or in ROM, and by default user defined words are stored in RAM (which means new Forth words won't survive a power-cycle).

STM8EF offers the **NVM** mode for compiling user Forth words to Flash memory using the STM8S *IAP* feature (In Application Programming). When programming a STM8EF device, it's possible to switch between the modes **RAM** and **NVM**. Words added in **RAM** mode are useful for interpreter use cases, like testing.

## Forth Applications in Flash

As an example on how to work with the NVM mode, the following code snippet demonstrate how to define a new greeting word, and then set it as the start word in persistent memory.

```
FILE ( non-interactive mode )
NVM
: mystart CR 3 FOR R@ . NEXT CR ." Hi!" CR ;
' mystart 'BOOT !
RAM 
COLD
 3 2 1 0
Hi!
```

`NVM` unlocks the Flash memory, and the core words `CONTEXT`, `CP`, and `OVERT` keep the vocabulary lists consistent. `RAM` locks the Flash memory and makes the pointers `LAST` and `CP` persistent. After defining the simple startup word `mystart`, `'` (tick) retrieves its address, `'BOOT` gets the address of the startup word pointer, and `!` stores the address of the startup word.

With a startup word it's also possible to initialize the application, e.g. for starting the background task. Here is a very simple example, that shows a running counter on the 3 digit 7S-LED display of a W1209:

```
FILE \ non-interactive mode
NVM
: show TIM U. ;
: startup [ ' show ] LITERAL BG ! CR ;
' startup 'BOOT !
RAM 
HAND ok
```

The example first sets `NVM` mode, then defines `show` to print the value of the background ticker `TIM` (by default, character output like `.` in background tasks go to the board UI, e.g. LED display and pushbuttons). The definition of the word `startup` uses `[` and `]` to change to the interpreter, fetch the address of `show`, and insert it into the compiled code with `LITERAL`. `BG` gets the address of the background task pointer to which the literal value from the stack is stored with `!`. After that `RAM` changes the operating mode back to RAM, and makes the list pointers persistent. After the next reset, the background tasks starts running before control is given to the user.

## Forth VARIABLE in NVM mode

In Forth, variables consist of a word in the dictionary, which use the word DOVAR in the "code field", and at least one RAM cell in the parameter field. The role of DOVAR is to put the address of the first RAM cell on the data stack. In STC (Subroutine Threaded Code, the Forth model STM8EF uses), the code field is the first "entry" of the parameter field. The problem with STC code in Flash is that the parameter field of a word is also in Flash, and thus can't be changed (it's basically a constant).

Basic RAM memory management, and an extra level of indirection are required. 94d49aa implements RAM memory management, and a extra level of indirection for code in ROM by replacing `DOVAR` with `DOVAR @`. All this is transparent to the user, and it also works for arrays, e.g.:

```
: cells 2* ;
NVM
VARIABLE abc 9 cells ALLOT
RAM
abc 10 cells $55 FILL
```

The word `cells` is a helper word for using the `CELLS` idiom for address calculations.`NVM` switches to Flash mode, `VARIABLE` and `ALLOT` define the variable word `abc` and transparently allocate 10 cells (20 bytes) of RAM storage. `RAM` switches back to RAM mode. The array represented by the word `abc` is filled bytewise with the value 0xFF. 

The feature works transparently with the following programming workflow:

1. start a session by flashing the µC, or reset
2. optionally write some test code in `RAM` mode, define and use `RAM` mode helper words like [IVEC!](https://github.com/TG9541/stm8ef/wiki/STM8S-eForth-Programming#low-level-interrupts-in-forth), or [define startup words](https://github.com/TG9541/stm8ef/wiki/STM8S-eForth-Programming#defining-start-up-code)
3. run `COLD`
4. run `NVM` to define words or variables in Flash memory
5. run `RAM` to make pointers to the newly defined words, and also to variable RAM allocation persistent
6. return to 1. (reset), 2. (test your code, preferably automated), or to 4. (write more persistent code)

Requirements, assumptions and technical details of the feature are described in [issue #16](https://github.com/TG9541/stm8ef/issues/16), and preview binaries are available ([stm8ef-bin.zip](https://github.com/TG9541/stm8ef/files/801873/stm8ef-bin.zip)). The feature is now in `develop` for review and comment, and will be merged to `master` before release 15.

The STM8S also offers EEPROM memory (128 bytes to 1 KiB depending on the variant) which can be used for storing data. There are no plans to automate EEPROM memory allocation since in most cases addresses need to stay the same when extending a program.

## Resetting the NVM to default

The word `RESET` provides a reset to default feature for the vocabulary in NVM and RAM. It also resets the `'BOOT` vector and other initialization values.

## Technical background of Compile to Flash

Normally, new words are added to the head of the dictionary (a linked list). However, new words can be added in NVM or RAM modes, and linking words in NVM with words in RAM obviously breaks the link as soon as device is switched off. 

Many Forth implementations have more than one dictionary. eForth was designed as an easily portable minimal Forth, and parts of the code for maintaining multiple dictionaries was removed (along with multi-user features).

The solution here is to add new words in RAM to the head of the list, while words in Flash get inserted just in front of the first word in RAM. 

With the word `NVM` the Flash memory is unlocked, and the CP (head of list) is set to NVM in compiler mode (after `:` or `]`), and to RAM in interpreter mode after `;` or `[`). The vocabulary in RAM is hidden in compiler mode, and visible in interpreter mode. The word `RAM` stores the pointers to the last word (LAST), and to the *head of list* to the initialization table in Flash memory. It then changes the *head of list* pointer to RAM.

Most of the functionality relies on the words `HERE`, `CONTEXT`, and `OVERT`, which observe the modes NVM and RAM, as well as the modes compiler and interpreter.

In `CREATE`, temporarily switching to `] ... [` is necessary. This is possible because `VARIABLE` and `CREATE` can't be used in compiler mode.

In `,`, `C,`, and `$,"` the default `CP` is used instead of the "INTERPRETER - COMPILER" mode dependent word `HERE`.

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

## Limitations of Compile to Flash

One of the problems with this approach is that the number of write cycles to Flash memory is limited. However, the 100 write cycles mentioned in the data sheet only concern the guaranteed 20 years data retention at 55°C ambient temperature. At room temperature, writing 1000 or 10000 times is likely to work for a development device (which can be replaced if it fails). In the future the concept can be extended to using EEPROM for memory cells with frequent write operations.
