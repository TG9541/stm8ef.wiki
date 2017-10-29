# STM8 eForth

This Wiki provides information on the following topics:
 
* [[STM8 eForth Programming|STM8S eForth Programming]] with how-tos and documentation (e.g. interrupts, start-up code)
* [[STM8S Value Line Gadgets]] documents supported boards
* general [[STM8 Programming|STM8S Programming]] with infos about using SDCC (e.g. C, the assembler, and the simulator uCsim)

The repository is accompanied by a [project on hackaday.io](https://hackaday.io/project/16097-eforth-for-cheap-stm8s-value-line-gadgets) where progress and use cases can be discussed with the maker community.

## About STM8EF

TG9541/STM8EF is a highly optimized, and extended, version of Dr. C.H.Ting's [[eForth for the STM8S Discovery|http://www.forth.org/svfig/kk/07-2010.html]]. It aims to be a very lightweight "untethered" Forth for low-end STM8 µCs with a maximum "feature-to-binary-size" ratio. With the kind permission of the original author TG9541/STM8EF has a permissive Open Source [license](https://github.com/TG9541/stm8ef/blob/master/LICENSE.md).

Other open-source µC Forth implementations have a richer feature set, and a bigger community, than STM8EF (e.g. [AmForth](http://amforth.sourceforge.net/) for AVR8 and MSP430, [Mecrisp](http://mecrisp.sourceforge.net/) for MSP430, or [Mecrisp-Stellaris](https://github.com/jeelabs/mecrisp-stellaris) for Cortex-M) but STM8 eForth is catching up. 

Carefully designed embedded control features (e.g. background task, RAM and Flash management), and a framework approach, turn STM8 eForth into a powerful tool for very low-cost STM8 Value Line devices. It has received valuable contributions from the Forth community (not all of which have been tracked by GitHub). Thanks a lot :-)

[![Krihelimeter](http://krihelinator.xyz/badge/TG9541/stm8ef)](http://krihelinator.xyz/repositories/TG9541/stm8ef)

## About eForth
eForth is a [[well documented|http://www.exemark.com/FORTH/eForthOverviewv5.pdf]] implementation of Forth by [[Bill Muench|http://www.greenarraychips.com/home/about/bios.html]], and Dr. C.H. Ting. eForth is based on a set of about 30 core words written in assembly language (or in C), and higher level Forth words, like interpreter and compiler, were implemented using Forth core words (Forth written in Forth). Since only the core words must be rewritten target, eForth has been ported to many µCs and µPs. 

## About Forth
[[Forth|http://www.forth.org/]], the programming language that does things differently, is the work of [[Charles H. Moore|https://en.wikipedia.org/wiki/Charles_H._Moore]] and others. 

There are many on-line Forth resources. Some of the most notable are:

* Leo Brodie's books [Starting Forth](https://www.forth.com/starting-forth/), and [[Thinking Forth|http://thinking-forth.sourceforge.net/]]
* scans of the magazine [[Forth Dimensions|http://www.forth.org/fd/contents.html]] ([[indexed|https://www.complang.tuwien.ac.at/forth/forth-dimensions/]])
* some issues of [[Forthwrite, the FIG UK Magazine|http://www.figuk.plus.com/articles/]]
* publications by the German [[Forth-Gesellschaft e.V.|https://www.forth-ev.de/]] (many German, some in English).