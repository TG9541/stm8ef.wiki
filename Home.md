# STM8 eForth Wiki Home

Welcome to the STM8 eForth Wiki! 

STM8 eForth is a very small embedded programming environment for the STM8 family of reliable 8bit MCUs that helps you develop and debug your application, and that stays in your device. It's ready when you need it.

If you like STM8 eForth [give it a ⭐](https://github.com/TG9541/stm8ef)!

A team of authors regularly updates the following topics:
 
* [[a gentle step-by-step introduction to STM8 eForth|STM8 eForth Programming]] 
* [[example code|STM8 eForth Example Code]] (demos, libraries and projects)
* [[supported boards|STM8S Value Line Gadgets]], e.g. thermostats, breakout boards (see sidebar)
* [[STM8 programming tips|STM8S Programming]] with a focus on SDCC (assembler, C-compiler and simulator)
* [[STM8 Low Density device families|STM8 Low Density Devices]] comparison
* technical docs (see sidebar or [list of contents](https://github.com/TG9541/stm8ef/wiki/_pages))

The [issue tracker](https://github.com/TG9541/stm8ef/issues?utf8=%E2%9C%93&q=is%3Aissue) and the [[releases overview|STM8 eForth Releases Overview]] also contain a lot of useful information. For discussing general topics and for questions please use [Discussions](https://github.com/TG9541/stm8ef/discussions). You'll need a GitHub account ([create one here](https://github.com/signup)). 

If you have comments or if you'd like to contribute a page or work on a topic, please contact the authors.

## About STM8 eForth

TG9541/STM8EF is an improved version of [Dr. C.H.Ting's STM8 eForth](http://www.forth.org/svfig/kk/07-2010.html) for the STM8S Discovery. With the kind permission of the original author it provides a [permissive FOSS license](https://github.com/TG9541/stm8ef/blob/master/LICENSE.md).

Thanks to innovations and contributions from experienced and skilled members of the Forth community STM8 eForth has found its place as a tiny but very usable embedded Forth system. Thanks a lot :-)

STM8 eForth is a very lightweight interactive Forth for low-end STM8 µCs with a good "feature-to-binary-size" ratio:

The STM8 architecture is very well suited for interactive embedded Forth systems, and STM8S Low, Medium and High Density devices, and most STM8L devices are supported. STM8 eForth provides carefully designed embedded control features (e.g. Background and Idle Tasks, interrupts, RAM and Flash operation), [e4thcom](https://wiki.forth-ev.de/doku.php/en:projects:e4thcom) support, and a framework approach for board support. Interactive development is possible even with STM8S Low Density devices (e.g. [W1209 data logging thermostat](https://github.com/TG9541/W1209)).

Experienced Forth practitioners found STM8 eForth very usable, even when compared with open-source µC Forth systems that have a richer feature set, or that target more powerful hardware. STM8 eForth favors a practical approach with respect to standardization: when gaps in the original eForth functionality have to be filled, inspiration is taken from Forth-79, Forth-83, FIG-Forth or ANS-Forth. Some solutions for embedded devices are cutting-edge (e.g. Manfred Marlow's `VOC` extensions).

@Picatout adapted the original STM8EF for the NUCLEO-8S208RB: [Picatout/stm8_eForth](https://github.com/Picatout/stm8_eForth) is certainly worth checking out!

### Goals of the STM8 eForth Project

This project has the following goals:

* share the [fun of programming in Forth](https://github.com/TG9541/stm8ef/wiki/STM8-eForth-Programming)
* provide an easy to use [Forth kit](https://github.com/TG9541/stm8ef-modular-build) for STM8 µCs
* engage with the Forth community on core, development environment, libraries, and applications,
* support projects that apply STM8 eForth for embedded control 
* provide board support for [common low-cost Chinese control boards][WG1]
* maximize the product *features* * *free space* (for fun and profit)

[WG1]: https://github.com/TG9541/stm8ef/wiki/STM8S-Value-Line-Gadgets

The GitHub repository has a sister project [eForth for Cheap STM8S Gadgets on Hack-a-Day](https://hackaday.io/project/16097-eforth-for-cheap-stm8s-value-line-gadgets). There are other projects HaD projects and GitHub repositories that use STM8 eForth code (some or listed in [[STM8 eForth Example Code]]).


## About eForth

eForth is a [[well documented|http://www.exemark.com/FORTH/eForthOverviewv5.pdf]] implementation of a basic Forth by [[Bill Muench|http://www.greenarraychips.com/home/about/bios.html]] and [Dr. C.H. Ting](http://www.ultratechnology.com/efzen.htm).

eForth is based on a set of about 30 Forth core words written in assembly or C instead of using meta-compilation from another Forth system. Higher level words, e.g. for interpreter and compiler, are written in Forth. As eForth was designed with portability in mind there are [implementations for many µCs and µPs](http://www.forth.org/eforth.html). 

Originally eForth used to be a DTC Forth (versions 1.x use an "inner interpreter") but some later implementation, like STM8 eForth, use the STC approach (versions 2.x use subroutine calls instead of an "inner interpreter").

Some eForth loop idioms, like `FOR .. AFT .. THEN .. NEXT` are notoriously "under-documented" - the page [[eForth FOR .. NEXT]] provides the "missing docs".

[ESP32forth](https://esp32forth.appspot.com/ESP32forth.html) is another actively supported eForth for a powerful µC.
 
## About Forth

[[Forth|http://www.forth.org/]], the programming language that does things differently, is the work of [[Charles H. Moore|https://en.wikipedia.org/wiki/Charles_H._Moore]] and others.

Traditionally, Forth systems target PCs with mass storage, keyboard and display, which embedded Forth systems don't have. In some cases Forth is the OS, in other cases Forth runs on top of CP/M, MSDOS, or a later OS with a GUI. A good example for a modern Forth system is [Gforth](https://www.gnu.org/software/gforth/). 

Examples for other embedded Forth systems are [AmForth](http://amforth.sourceforge.net/) for AVR8 and MSP430, [noForth](http://home.hccnet.nl/anij/nof/noforth.html) for MSP430, [Fast Forth](https://github.com/jean-michel/FAST-FORTH) for MSP430, [Mecrisp](http://mecrisp.sourceforge.net/) for MSP430, or [Mecrisp-Stellaris](https://github.com/jeelabs/mecrisp-stellaris) for Cortex-M.

Some CPUs use Forth words as their machine code. A good example is [J1](https://excamera.com/sphinx/fpga-j1.html), or the extraordinary [GA144](http://www.greenarraychips.com/).

There are many on-line Forth resources. Some of the most notable are:

* Leo Brodie's books [Starting Forth](https://www.forth.com/starting-forth/), and [[Thinking Forth|http://thinking-forth.sourceforge.net/]]
* scans of the magazine [[Forth Dimensions|http://www.forth.org/fd/contents.html]] ([[indexed|https://www.complang.tuwien.ac.at/forth/forth-dimensions/]])
* some issues of [[Forthwrite, the FIG UK Magazine|http://www.figuk.plus.com/articles/]]
* publications by the German [[Forth-Gesellschaft e.V.|https://www.forth-ev.de/]] (mostly German, some in English).