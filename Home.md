# STM8 eForth Wiki Home

This Wiki provides information on the following topics:
 
* Interactive [[STM8 eForth Programming]] with how-tos and documentation (e.g. interrupts, start-up code)
* [[STM8S Value Line Gadgets]] documents supported boards (e.g. thermostats, breakout boards)
* [[STM8 Programming|STM8S Programming]] general information, e.g. on using SDCC (assembler, C-compiler and simulator)

The GitHub repository is associated with the hackaday.io project [eForth for cheap STM8S gadgets](https://hackaday.io/project/16097-eforth-for-cheap-stm8s-value-line-gadgets). There are several projects, and GitHub repositories that apply STM8 eForth code.

## About STM8 eForth

TG9541/STM8EF is an extended and highly optimized version of Dr. C.H.Ting's [[eForth for the STM8S Discovery|http://www.forth.org/svfig/kk/07-2010.html]]. It aims to be a lightweight "untethered" Forth for low-end STM8 µCs with a good "feature-to-binary-size" ratio. With the kind permission of the original author TG9541/STM8EF has a permissive Open Source [license](https://github.com/TG9541/stm8ef/blob/master/LICENSE.md).

Carefully designed embedded control features (e.g. background task, interrupts, RAM and Flash operation), [e4thcom](https://wiki.forth-ev.de/doku.php/en:projects:e4thcom) support, and a framework approach, turn STM8 eForth into a powerful tool for very low-cost STM8S Low Density devices (for an example see [W1209 data logging thermostat](https://github.com/TG9541/W1209)). Configurations for STM8S Medium Density, and High Density devices, as well as some STM8L Low Density devices, are also supported.

This project has the following goals:

* provide an easy to use [Forth kit](https://github.com/TG9541/stm8ef/wiki/STM8-eForth-Programming) for STM8 µCs,
* engage with the Forth community on core, development environment, libraries, and applications,
* provide board support for [common low-cost Chinese control boards][WG1], and
* maximize the product *features* * *free space* even for Low-End STM8 controllers (for fun and profit)

[WG1]: https://github.com/TG9541/stm8ef/wiki/STM8S-Value-Line-Gadgets

Some open-source µC Forth implementations have a richer feature set, or a bigger community (good examples are e.g. [AmForth](http://amforth.sourceforge.net/) for AVR8 and MSP430, [noForth](http://home.hccnet.nl/anij/nof/noforth.html) for MSP430, [Mecrisp](http://mecrisp.sourceforge.net/) for MSP430, or [Mecrisp-Stellaris](https://github.com/jeelabs/mecrisp-stellaris) for Cortex-M). STM8 eForth, however, has found its place thanks to innovations and valuable contributions by experienced Forth community members - Thanks a lot :-)

[![Krihelimeter](http://krihelinator.xyz/badge/TG9541/stm8ef)](http://krihelinator.xyz/repositories/TG9541/stm8ef)

## About eForth

eForth is a [[well documented|http://www.exemark.com/FORTH/eForthOverviewv5.pdf]] implementation of a basic Forth by [[Bill Muench|http://www.greenarraychips.com/home/about/bios.html]] and Dr. C.H. Ting. eForth is based on a set of about 30 Forth core words written in assembly or in C. Higher level words, e.g. for interpreter and compiler, are written in Forth. eForth was designed with portability in mind there are [implementations](http://www.forth.org/eforth.html) for many µCs and µPs.

## About Forth
[[Forth|http://www.forth.org/]], the programming language that does things differently, is the work of [[Charles H. Moore|https://en.wikipedia.org/wiki/Charles_H._Moore]] and others. 

There are many on-line Forth resources. Some of the most notable are:

* Leo Brodie's books [Starting Forth](https://www.forth.com/starting-forth/), and [[Thinking Forth|http://thinking-forth.sourceforge.net/]]
* scans of the magazine [[Forth Dimensions|http://www.forth.org/fd/contents.html]] ([[indexed|https://www.complang.tuwien.ac.at/forth/forth-dimensions/]])
* some issues of [[Forthwrite, the FIG UK Magazine|http://www.figuk.plus.com/articles/]]
* publications by the German [[Forth-Gesellschaft e.V.|https://www.forth-ev.de/]] (mostly German, some in English).