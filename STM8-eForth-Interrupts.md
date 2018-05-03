# Low-level Interrupts in Forth

STM8EF offers a background task which runs input-processing-output code with a constant rate. However, for working with certain STM8S peripherals low-level interrupts are required. 

For coding interrupts in Forth, a lightweight context switch was implemented: almost all aspects are under user control, but a certain pattern has to be observed. By default the data stack is 8 cells deep, but that should be sufficient for the use case (please read below). Low-level interrupts run with the highest "software" priority (higher than the background task).

Low level interrupt code depends on the following words:

* `SAVEC` to save the context
* `IRET` to restore the context and return from the interrupt

## Wake-Up Timer Interrupt Example

The AWU is used to provide an internal wakeup time base that is used when the MCU goes
into Active-halt power saving mode. This time base is clocked by the low speed internal
(LSI) RC oscillator clock or the HSE crystal oscillator clock divided by a prescaler. Usage of the register names commencing with "AWU_" below are explained in the Reference Manual, Chapter 12.

As an example, the following code implements an AWU (Auto Wake Up) handler:

```
RAM
#require :NVM

\res MCU: STM8S103
\res export AWU_APR
\res export AWU_TBR
\res export AWU_CSR1
\res export INT_AWU
DECIMAL

:NVM              \ interrupt handler
  SAVEC AWU_CSR1 C@ IRET
;RAM INT_AWU !

NVM
: initawu  ( -- ) \ AWU period about 1s
  31 AWU_APR C!   12 AWU_TBR C!   16 AWU_CSR1 C!
;

: HALT ( -- )    \ encodes the STM8 `HALT` instruction
  [ $8E C, ]
;
RAM

\\ Example
initawu HALT \ test - will return after the AWU period
```

The "nameless" interrupt handler is initiated with `:NVM` (put start address on stack, switch to `NVM` mode, start compiler mode). It first does a Forth VM context switch with `SAVEC`. Reading `AWU_CSR1` then clears the AWU interrupt flag, and `IRET` restores the Forth VM context, and returns to with the STM8 IRET instruction. The stack can be left unbalanced (`DROP` isn't required). `;RAM` switches back to interpreter mode, and the start address of the handler (which is still on the stack) is then written to the AWU interrupt vector.

`initawu` initializes the Auto Wakeup Timer to about 1s delay, and the word `HALT` encodes the STM8 HALT instruction that shuts down the CPU clock until an interrupt occurs. 

When `initawu` followed by `HALT` is executed, the CPU stops, and returns after the Auto Wake-Up Timer interrupt was handled.

## Guidelines for STM8 eForth Interrupt Code
When writing interrupt handlers in Forth, the following practice is highly recommended:

* interrupts should only be used for low-level code, e.g. for using µC peripherals that require interrupts to work
* great care should be taken regarding data- and return stack use (5 out of a maximum of 8 levels should be sufficient)
* only the data processing that's absolutely required for meeting the application's timing constraints should be performed. The rest should be done in a low-priority task (e.g. background)
* the code should be fast - if in doubt use pin-debugging with a scope or a simple logic analyzer for testing the timing
* high-level words, e.g, output string formatting, should not be used unless a proper context switch has been done (example: background task code in `forth.asm`)
* when using character I/O potential side effects should be carefully assessed
