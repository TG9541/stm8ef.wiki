# Low-level Interrupts in Forth

STM8EF offers a background task which runs input-processing-output code with a constant rate. However, for working with certain STM8S peripherals low-level interrupts are required. 

For coding interrupts in Forth, a lightweight context switch was implemented: almost all aspects are under user control, but a certain pattern has to be observed. By default the data stack is 8 cells deep, but that should be sufficient for the use case (please read below). Low-level interrupts run with the highest "software" priority (higher than the background task).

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

