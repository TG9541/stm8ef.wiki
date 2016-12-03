# Compile to Flash

While eForth implementations for PCs normally keep the complete dictionary in RAM, STM8EF has the core dictionary in ROM. New user defined words are stored in RAM, and unless the code is dumped out, and all the absolute addresses get relocated, development of new functionality in such an environment isn't practical. 

Compiling Forth words to Flash memory solves this problem, as it allows for extending the persistent vocabulary. The STM8S architecture greatly facilitates this by allowing actual byte wise write operations to Flash memory (so called IAP, In Application Programming). Since STM8S µCs also have true EEPROM memory (128 bytes to 1 KiB) which can be used for IAP in a very similar fashion, the term NVM (Non-Volatile Memory) as a common name for Flash and EEPROM. 

## Approach for Compile to Flash

Most Forth implementations keep different vocabularies in distinct lists. Since eForth was designed as an easily portable system, parts of the code for maintaining multiple dictionaries was removed (along with multi-user features).

The problem with extending the dictionaries in NVM and RAM alternatively is that new words normally are added to the head of the list. The head of the list can be in NVM or in RAM, but linking words in NVM with words in RAM obviously breaks the list as soon as the RAM contents is lost. The solution here is to add new words in RAM to the head of the list, while words in Flash get inserted just in front of the first word in RAM. To control whether words should be added to RAM or to ROM, there are two modes of operation: `RAM` and `NVM`. 

With the word `NVM` the Flash memory is unlocked, and the CP (head of list) is set to NVM in compiler mode, and to RAM in interpreter mode. The vocabulary in RAM is likewise hidden in compiler mode, and visible in interpreter mode. The word `RAM` first writes the pointer to the last word (LAST), and to the head of list in NVM to the initialization table in the Flash memory, and then changes the head of list to RAM.

Most of the functionality relies on the words `HERE`, `CONTEXT`, and `OVERT`, which take into account the modes NVM and RAM, as well as the modes compiler and interpreter.

In `CREATE`, temporarily switching to `] ... [` was necessary. This should do no harm because `VARIABLE` and `CREATE` can't be used in a `:` definition anyway.

In `,`, `C,`, and `$,"` the default `CP` is used, instead of the "INTERPRETER - COMPILER" mode dependent word `HERE`.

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

## Setting a Startup Word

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

Setting a startup word is also a good way for first initializing an application, and then starting the background control task. Here is a very simple example, that shows a running counter on the 3 digit 7S-LED display of a W1209:

```
FILE ( non-interactive mode )
NVM
: bg TIM U. ;
: start [ ' bg ] LITERAL BG ! CR ;
' start 'BOOT !
RAM 
HAND ok
```

The example first sets `NVM` mode, then defines `bg` to prints out the value of the background ticker `TIM` (character output like `.` in background tasks automatically go to the board UI, e.g. LED display, and pushbuttons). The definition of the word `start` uses `[` and `]` to change to the interpreter, fetch the address of `bg`, and insert it into the compiled code with `LITERAL`. `BG` gets the address of the background task pointer to which the literal value from the stack is stored with `!`. After that `RAM` changes the operating mode back and makes the list pointers persistent. 

## Resetting the NVM to default

The word `RESET` provides a reset to default feature for the vocabulary in NVM and RAM. It also resets the `'BOOT` vector and other initialization values.

## Limitations of Compile to Flash

One of the problems with this approach is that the number of write cycles to Flash memory is limited. However, the 100 write cycles mentioned in the data sheet only concern the guaranteed 20 years data retention at 55°C ambient temperature. Writing 1000 or even 10000 times at room temperature likely is no big deal for a development device which can be replaced if it fails. In the future the concept can be extended to using EEPROM for memory cells with frequent write operations.