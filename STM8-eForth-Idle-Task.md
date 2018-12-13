# IDLE Feature

With issue #187 ([Release 2.2.22](https://github.com/TG9541/stm8ef/releases/tag/2.2.22)) a console IDLE feature was added. It's equally easy to use as the [[Background Task|STM8 eForth Background Task]] but it runs in the console context. The main applications are fast protocol handlers, interpreters, state machines, and similar task with best-effort fast response. 

Here is an example:

```Forth
#require 'IDLE   
\ note: 'IDLE is "$0066 CONSTANT 'IDLE" (fixed memory adbe dress)

VARIABLE tally

: idletask ( -- ) 
   \ idle code must be stack neutral!
   tally @ 1+ DUP TALLY ! $F000 AND 0= OUT!
   ;

' idletask 'IDLE !  \   set IDLE execution vector to word idletask
```

When the console waits for input, `idletask` makes a board outputs flash (e.g. LED). An STM8 with 16MHz clock flashes the LED about 34 times per minute. This means that one IDLE loop iteration takes about 8.65µs = 34s/60/65536.

In an `'IDLE` task, Forth interpreter words can be used with the help of the [EVALUATE](https://github.com/TG9541/stm8ef/blob/master/lib/EVALUATE) feature.

For an example it's possible to evaluate strings sent from a guest, e.g. via a wireless interface. Under very specific conditions it's even possible to compile code to     

## IDLE Task Restrictions and Limitations

The following restrictions apply:
* the run time of an idle task must not exceed 1ms
* character output should be used with care