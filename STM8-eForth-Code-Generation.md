STM8 eForth is an Subroutine Threaded (STC) Forth with 16bit word width. STC means that executing compiled code does't require an "Inner Interpreter" since compiled Forth is simply executable machine code with subroutine calls.

However instead of just "calling" everything, the STM8 eForth compiler applies the following optimizations:
* native BRANCH (JP <TARGET>) instead of `CALL BRANCH <TARGET>` 
* EXIT (RET) instead of (`CALL EXIT`)
* relative CALL (CALLR) for Forth words that are within reach (2 bytes opcode)
* pseudo-opcode for DOLIT (TRAP <LITERAL>) instead of `CALL DOLIT <LITERAL>`
* [[Alias words|STM8 eForth Alias Words]] for indirect dictionary entries with target evaluation at compile-time 

Compiled Forth code and assembly code can be mixed as long as certain rules are followed.
Forth code can be mixed with assembly code in the following way:

The [STM8EF glossary `docs/words.md`](https://github.com/TG9541/stm8ef/blob/master/docs/words.md) (a list of Forth words in `forth.asm`) describes what words using a n extended data-flow notation:

```
;       @       ( a -- n )      ( TOS STM8: -- Y,Z,N )
;       Push memory location to stack
```

`@` (read) gets address `a` from the stack, reads the 16bit cell at the 16bit address `a` and puts the value `n` on the stack (the Forth stack comment conventions are described [here](http://www.forth.org/forth_style.html)). The second part can be safely ignored (for core programming in assembly this can be read as: "*After execution of `@` the register `Y` contains the `TOS` (top of stack) value, and the `Z` (zero), and `N` (negative) flags correspond to `n`*").

The STM8 eForth [library folder](https://github.com/TG9541/stm8ef/tree/master/lib) contains a number of words that create machine code at compile time (e.g. [SLR](https://github.com/TG9541/stm8ef/blob/master/lib/SRL)). 