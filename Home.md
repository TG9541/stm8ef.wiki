# STM8 eForth

This Wiki provides information on the following topics:
 
* Practical [[STM8S eForth Programming]] with features like interrupt and start-up code
* the [[STM8S eForth Compile to Flash]] IAP (In Application Programming) feature
* [[STM8S eForth Background Task]] operation
* [[STM8S Value Line Gadgets]] describes supported boards
* general [[STM8S Programming]] covers aspects of the SDCC tool chain, e.g. C and assembly programming 

The repository is accompanied by a [project on hackaday.io](https://hackaday.io/project/16097-eforth-for-cheap-stm8s-value-line-gadgets), where progress is tracked, and additional information is available.

## About STM8EF

TG9541/STM8EF is an extended version of Dr. C.H.Ting's [[eForth demo for the STM8S Discovery|http://www.forth.org/svfig/kk/07-2010.html]] that aims to be a very lightweight embedded "untethered" Forth system for low-end STM8 µCs with a maximum "feature-to-binary-size" ratio. With the kind permission of the original author, TG9541/STM8EF is published as Free Open Source Software (see [license](https://github.com/TG9541/stm8ef/blob/master/LICENSE.md)).

Many open-source embedded Forth systems provide a richer feature set than STM8EF (e.g. [AmForth](http://amforth.sourceforge.net/) for AVR8 or MSP430, [Mecrisp](http://mecrisp.sourceforge.net/) for MSP430, or [Mecrisp-Stellaris](https://github.com/jeelabs/mecrisp-stellaris) for Cortex-M). However, carefully designed features for embedded control (e.g. background task, and interrupts) turn STM8EF into a powerful programming platform for STM8 Value Line based devices.


## About eForth
eForth is a notable implementation of Forth by [[Bill Muench|http://www.greenarraychips.com/home/about/bios.html]], and Dr. C.H. Ting. eForth based on a set of about 30 core words written in assembly language. Higher level Forth words, as well as interpreter and compiler, are implemented using Forth core words (Forth written in Forth).

eForth has been ported to many µCs and µPs, and is [[well documented|http://www.exemark.com/FORTH/eForthOverviewv5.pdf]]. 

## About Forth
[[Forth|http://www.forth.org/]] is the work of [[Charles H. Moore|https://en.wikipedia.org/wiki/Charles_H._Moore]]  and others. 

There are many resources on Forth available. Some of the most notable are:

* Leo Brodie's book [[Thinking Forth|http://thinking-forth.sourceforge.net/]],
* scans of past issues of the magazine [[Forth Dimensions|http://www.forth.org/fd/contents.html]] ([[indexed|https://www.complang.tuwien.ac.at/forth/forth-dimensions/]])
* some issues of [[Forthwrite, the FIG UK Magazine|http://www.figuk.plus.com/articles/]]
* publications by the German [[Forth-Gesellschaft e.V.|https://www.forth-ev.de/]] (in German).
