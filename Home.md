# tg9541/stm8ef

The tg9541/stm8ef Wiki shall provide information on how to use Dr. C.H. Ting's port of [[eForth|http://www.forth.org/eforth.html]] for the STM8S Discovery with current FOSS tools, but also on how to use it on STM8SF003F3 based commodity devices for fun and profit (recreational & educational purposes). [[Forth|http://www.forth.org/]], and stm8ef.asm are the work of [[Charles H. Moore|https://en.wikipedia.org/wiki/Charles_H._Moore]], [[Bill Muench|http://www.greenarraychips.com/home/about/bios.html]], and [[Dr. C.H. Ting|http://www.ultratechnology.com/people.htm#Ting]], and my contributions are limited to bug fixes, and keeping it accessible to a new generation of programmers.

There are many resources on Forth available. Some of the most notable are Leo Brodie's book [[Thinking Forth|http://thinking-forth.sourceforge.net/]], scans of past issues of the magazine [[Forth Dimensions|http://www.forth.org/fd/contents.html]], or publications by the German [[Forth-Gesellschaft e.V.|https://www.forth-ev.de/]] (in German).

eForth is a notable implementation of Forth using a set of just 30 core words. The implementation of both core (assembly language), as higher level Forth (Forth) is [[well documented|http://www.exemark.com/FORTH/eForthOverviewv5.pdf]]. The port of [[eForth to the STM8S Discovery|http://www.forth.org/svfig/kk/07-2010.html]] was a PoC by Dr. C.H. Ting based on a prior 68HC11 implementation.

In this wiki I added some pages about [[STM8S Programming]] and [[STM8S Value Line Gadgets]] to help you get started.

Simple [[eForth Background Task]] operation is possible: the target isn't real multitasking, but simple `INPUT` - `PROCESS` - `OUTPUT` tasks that can be developed and tested interactively. This is sufficient for most Arduino-like embedded control applications.