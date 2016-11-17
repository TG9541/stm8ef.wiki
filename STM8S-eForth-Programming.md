# Practical STM8S eForth Programming

This page covers practical eForth programming of STM8S µCs with STM8EF as a self-contained programming environment. It's assumed that STM8EF has already been programmed to the µC, e.g. using a ST-LINK ICP interface.

## Transferring Forth code

STM8EF is an interactive environment where it's possible to store programs permanently, but the µC doesn't contain enough memory for storage of source code, and hence it makes little sense to have a editor for Forth screens in it. 

Instead, source code should be stored on a host computer, and transferred to the µC line-by-line (e.g. with the help of [ascii-xfr](https://linux.die.net/man/1/ascii-xfr)).

For transferring programs, which can also incorporate interpreted sections, STM8EF can be switched to `FILE` mode. In `FILE` mode, instead of the ` OK` prompt a "pace character" (ASCII `VT`) for handshake with an ASCII uploader is sent. 

After the transfer, `HAND` can be used to switch back to interactive mode.

The general pattern is this:

```
FILE
( lines 
  with instructions
  here )
HAND
```

The following program `ledmon` for the W1209 board is a minimal RAM monitor that runs in the background:

```
FILE NVM
( W1209 background memory monitor - keys: set:'A', +:'B', -:'D' )
: addr   ( -- a ) 0 ;
: inc   ( -- ) 1 addr +! ;
: dec   ( -- ) -1 addr +! ;
: cadr  ( -- )  DUP 66 = IF inc THEN 68 = IF dec THEN ;
: disp  ( -- ) addr BKEY IF ? ELSE  @ C@ . THEN ;
: ledmon  ( -- ) HEX ?KEY IF cadr ELSE disp THEN ;

( start word: initialization of ledmon background task )
: start   ( -- ) 
  128 addr !
  [ ' ledmon ] LITERAL BG ! ;
' start 'BOOT !
RAM HAND
```

When the program is transferred through the serial interface, `FILE` first switches to non-interactive mode, and `NVM` then activates IAP mode (see [[STM8S eForth Compile to Flash]]). The words that compose `ledmon` are then compiled. The word `start` is the initialization code that sets `addr` to the initial RAM address for the monitor and starts the background task by setting `BG` to the address of `ledmon`. Finally, the address of `start` is used as the boot routine by storing it to the `'BOOT` vector.