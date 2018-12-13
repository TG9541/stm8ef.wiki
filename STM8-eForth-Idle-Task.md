# IDLE Feature

#187 adds an IDLE feature which is similar to the [[Background Task|STM8 eForth Background Task]] but it runs in the console context while the console is idle.

Here is an example:

```Forth
#require 'IDLE
\ this is "$0066 CONSTANT 'IDLE" (independent of the revision)
VARIABLE TALLY
: testidle TALLY ( -- ) 
  \ idle code must be stack neutral!
  @ 1+ DUP TALLY ! $F000 AND 0= OUT!
;
' testidle 'IDLE !  \   set IDLE execution vector to word testidle
```

When the console waits for input, `testidle` makes a board outputs flash (e.g. LED). An STM8 with 16MHz clock flashes the LED about 34 times per minute. This means that one IDLE loop iteration takes about 8.65µs = 34s/60/65536.

The following restrictions apply:
* the run time of an idle task must not exceed 1ms
* character output should be used with care