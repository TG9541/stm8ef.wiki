## STM8 eForth Compiler Code Generation 

STM8 eForth is an Subroutine Threaded (STC) Forth with 16bit word width. STC means that executing compiled code does't require an "Inner Interpreter" since compiled Forth is simply executable machine code with subroutine calls.

However instead of just "calling" everything, the STM8 eForth compiler applies the following optimizations:
* STM8 `JP <TARGET>` instead of `CALL BRANCH <TARGET>` 
* STM8 `RET` instead of `CALL EXIT`
* STM8 `CALLR` (relative `CALL`) for Forth words that are within reach (2 bytes opcode)
* pseudo-opcode for `DOLIT` with `TRAP <LITERAL>` instead of `CALL DOLIT <LITERAL>`
* [[Alias words|STM8 eForth Alias Words]] for indirect dictionary entries with target evaluation at compile-time 

Compared with standard eForth STC code, these optimizations lead to improved code density (in many cases on a par with 16bit DTC code).  

## Forth Words in Assembly

When writing Forth words in assembly code `X`, the Data Stack Pointer, should remain unchanged (except for stack pointer manipulation).

The STM8 eForth [library folder](https://github.com/TG9541/stm8ef/tree/master/lib) contains a number of words that create machine code at compile time (e.g. [SLR](https://github.com/TG9541/stm8ef/blob/master/lib/SRL)). 

```Forth
: SRL ( n -- n )   \ SRL: shift right logical (unsigned divide by 2)
   \ LDW Y,X , LDW X,(X) , SRLW X , EXGW X,Y , LDW (X),Y
   [ $9093 , $FE C, $54 C, $51 C, $FF C, ]
   ;
```

Since the STM8 instruction set isn't fully symmetrical, this code performs a little "dance" between `X` and `Y` registers. 

Since STM8 addressing modes using the `X` registers are more compact than those using the `Y` register, the helper word `DOXCODE` can be used for compact assembly code:

```Forth
\ STM8: CRC-16-ANSI,  polynomial x16 + x15 + x2 + 1
#require DOXCODE

  : CRC16 ( n c -- n )
  \ CRC-16-ANSI (seed with -1 for Modbus CRC)
    XOR DOXCODE [
      $A608 ,  \         LD      A,#8
      $54 C,   \ 1$:     SRLW    X
      $2407 ,  \         JRNC    2$
      $01 C,   \         RRWA    X   ; XOR X,#0xA001
      $A801 ,  \         XOR     A,#0x01  
      $01 C,   \         RRWA    X
      $A8A0 ,  \         XOR     A,#0xA0
      $01 C,   \         RRWA    X
      $4A C,   \ 2$:     DEC     A
      $26F3 ,  \         JRNE    1$
    ] ;
```

## Mixing Forth Code and Assembly

Compiled Forth code and assembly code can be mixed as long as `X`, the Data Stack Pointer, remains unchanged (except for stack pointer manipulation).

The following code compiles either a `BSET <addr>,#<bit>` or a `BRES <addr>,#<bit>`:

```Forth
\ STM8EF : ]B!                                                         MM-170927
  \ Enable the compile mode and compile the code to set|reset the bit at addr.
  : ]B! ( 1|0 addr bit -- )
     ROT 0= 1 AND SWAP 2* $10 + + $72 C, C, , ]
; IMMEDIATE
```

In compiled Forth code `A`, `Y`, and `YTEMP` are working registers that, after the execution of most core Forth words, may contain the TOS value. Assembly can be mixed with core Forth words as follows:

The [STM8EF glossary `docs/words.md`](https://github.com/TG9541/stm8ef/blob/master/docs/words.md) (a list of Forth words in `forth.asm`) describes the effect on flags and scratchpad variables in an extended data-flow notation:

```
;       @       ( a -- n )      ( TOS STM8: -- Y,Z,N )
;       Push memory location to stack
```

For programming in assembly this can be read as: "*After execution of `@` the register `Y` contains the `TOS` (top of stack) value, and the `Z` (zero), and `N` (negative) flags correspond to `n`*"). The Forth stack comment conventions as described [here](http://www.forth.org/forth_style.html) 

