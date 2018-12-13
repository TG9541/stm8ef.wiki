# Low-level Interrupts in Forth

For working with certain STM8S peripherals low-level interrupts are required. 

For coding interrupts in Forth, STM8 eForth has a lightweight context switch feature: almost all aspects are under user control as long as a certain usage pattern is observed. By default, the data stack is 8 cells deep, which should be more than sufficient for the use case. Low-level interrupts run with the highest "software priority" (i.e. higher than the background task).

Low level interrupt code depends on the following words:

* `SAVEC`: save the context
* `IRET`: restore the context and return from the interrupt

Note that STM8 eForth has a [[Background Task|STM8 eForth Background Task]] feature for executing input-processing-output code with a constant rate, and an [[Idle Task|STM8 eForth Idle Task]], e.g. for implementing protocols with string evaluation. For these use cases no interrupt code is required.

## Wake-Up Timer Interrupt Example

As an example, the following code implements an AWU (Auto Wake Up) handler.

The AWU is used to provide an internal wake-up time base that can be used to return from the MCU "Active-Halt" power saving mode. This time base can be clocked by the low speed internal (LSI) RC oscillator clock or by the HSE crystal oscillator clock (both divided by a prescaler). Usage of the register names commencing with "AWU_" below are explained in the [STM8S Reference Manual](https://www.st.com/content/ccc/resource/technical/document/reference_manual/9a/1b/85/07/ca/eb/4f/dd/CD00190271.pdf/files/CD00190271.pdf/jcr:content/translations/en.CD00190271.pdf), Chapter 12.


```
RAM
#require :NVM

\res MCU: STM8S103
\res export AWU_APR AWU_TBR AWU_CSR1 INT_AWU

DECIMAL

:NVM              \ interrupt handler, headless code
   SAVEC
   AWU_CSR1 C@
   IRET
;RAM ( xt )

NVM 
( xt ) INT_AWU !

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

`initawu` initializes the Auto Wakeup Timer with about 1s delay, and the word `HALT` encodes the STM8 HALT instruction that shuts down the CPU clock until an interrupt occurs. 

When `initawu` followed by `HALT` is executed, the CPU stops, and returns through the execution of the Auto Wake-Up Timer interrupt.

## Guidelines for STM8 eForth Interrupt Code
When writing interrupt handlers in Forth, the following practice is recommended:

* interrupts should only be used for low-level code, e.g. for using µC peripherals that require interrupts to work
* care should be taken regarding data- and return stack use (8 levels should be more than sufficient, the return stack must be balanced)
* only the data processing that's absolutely required should be performed in interrupt routines. The rest should be done in a low-priority task (e.g. background)
* the code should be fast - if in doubt use pin-debugging with a scope or a simple logic analyzer for testing the timing
* high-level words, e.g, output string formatting, should not be used unless a proper context switch has been done (example: background task code in `forth.asm`)
* when using character I/O potential side effects should be carefully assessed
