# Idle Task

STM8 eForth can run code when the console is idle. It's almost as easy to use as the [[Background Task|STM8 eForth Background Task]] but it runs in the console context whenever the console is waiting for an input character from `?KEY`. 

The following table gives an overview of Background Task and Idle Task properties:

Property|Background Task|Idle Task
-|-|-
Max runtime|1ms|(1ms - Background Task runtime)
Min rate|1/5ms|1/(idle runtime)
Max rate|1/5ms|1/(console execution time)
Stack|deficated|shared, must be balanced
I/O|board I/O|console
PAD|dedicated|shared
Interpreter words|can't be use|with `EVALUATE`

Possible applications are fast protocol handlers, interpreters, state machines, and tasks with best-effort fast response in embedded systems. It's even possible to use the interpreter in an Idle Task with the STM8 eForth library word [`EVALUATE`](https://github.com/TG9541/stm8ef/blob/master/lib/EVALUATE)!

IDLE feature was added in issue [#187](https://github.com/TG9541/stm8ef/issues/187) ([Release 2.2.22](https://github.com/TG9541/stm8ef/releases/tag/2.2.22)). One of the first applications was a [MODBUS protocol handler](https://github.com/TG9541/stm8ef-modbus). 

Here is an example:

```Forth
#require 'IDLE   
\ note: 'IDLE is "$0066 CONSTANT 'IDLE" (fixed memory address)

VARIABLE tally

: idletask ( -- ) 
   \ idle code must be stack neutral!
   tally @ 1+ DUP TALLY ! $F000 AND 0= OUT!
   ;

' idletask 'IDLE !  \   set IDLE execution vector to word idletask
```

When the console waits for input, `idletask` makes a board outputs flash (e.g. LED). An STM8 with 16MHz clock flashes the LED about 34 times per minute. This means that one IDLE loop iteration takes about 8.65µs = 34s/60/65536.

In an `'IDLE` task, Forth interpreter words can be used with the help of the [EVALUATE](https://github.com/TG9541/stm8ef/blob/master/lib/EVALUATE) feature.

For an example it's possible to evaluate strings sent from a guest, e.g. via a wireless interface. Under very specific conditions it's even possible to compile code to `NVM` memory.

## IDLE Task Restrictions and Limitations

The following restrictions apply:
* the execution time of an idle task must not exceed 1ms (character rate at 9600 baud)
* character output should first switch the 'EMIT vector (sometimes just printing to the console is OK for debugging)