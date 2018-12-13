# STM8 eForth Wiki Home

Welcome to the STM8 eForth Wiki!

Here you'll find information on the following topics:
 
* A [[gentle step-by-step introduction to using STM8 eForth|STM8 eForth Programming]]
* [[STM8S Value Line Gadgets]] documents supported boards (e.g. thermostats, breakout boards)
* [[Example Code|STM8 eForth Example Code]] for inspiration
* Technical documentation, e.g. start-up code, interrupts or programming tools (please refer to the sidebar)
* [[STM8 Programming tips|STM8S Programming]] with the focus on SDCC (assembler, C-compiler and simulator)

Some topics, mainly community discussions, are easiest to find by clicking on *Pages* in the sidebar. The [Issue tracker](https://github.com/TG9541/stm8ef/issues?q=is%3Aissue+is%3Aclosed) and the [Release notes](https://github.com/TG9541/stm8ef/releases) also contain a lot of additional information.

## About STM8 eForth

TG9541/STM8EF is an improved version of [Dr. C.H.Ting's STM8 eForth](http://www.forth.org/svfig/kk/07-2010.html) for the STM8S Discovery. It aims to be a lightweight "untethered" Forth for low-end STM8 µCs with a good "feature-to-binary-size" ratio. With the kind permission of the original author it provides a [permissive FOSS license](https://github.com/TG9541/stm8ef/blob/master/LICENSE.md).

Carefully designed embedded control features (e.g. background task, interrupts, RAM and Flash operation), [e4thcom](https://wiki.forth-ev.de/doku.php/en:projects:e4thcom) support, and a framework approach, turn STM8 eForth into a powerful tool for very low-cost STM8S Low Density devices (for an example see [W1209 data logging thermostat](https://github.com/TG9541/W1209)). STM8S Medium and High Density devices, as well as some STM8L devices, are also supported.

This project has the following goals:

* provide an easy to use [Forth kit](https://github.com/TG9541/stm8ef/wiki/STM8-eForth-Programming) for STM8 µCs,
* engage with the Forth community on core, development environment, libraries, and applications,
* provide board support for [common low-cost Chinese control boards][WG1], and
* maximize the product *features* * *free space* even for Low-End STM8 controllers (for fun and profit)

[WG1]: https://github.com/TG9541/stm8ef/wiki/STM8S-Value-Line-Gadgets

With respect to Forth standardization, STM8 eForth takes a practical approach. When gaps in the original code had to be filled, inspiration was taken from Forth-79, Forth-83, FIG-Forth, ANS-Forth, and later standardization attempts. For interactive embedded control on simple devices it's best to use what fits the budget.

Some open-source µC Forth implementations have a richer feature set, or a bigger community (good examples are e.g. [AmForth](http://amforth.sourceforge.net/) for AVR8 and MSP430, [noForth](http://home.hccnet.nl/anij/nof/noforth.html) for MSP430, [Mecrisp](http://mecrisp.sourceforge.net/) for MSP430, or [Mecrisp-Stellaris](https://github.com/jeelabs/mecrisp-stellaris) for Cortex-M). STM8 eForth, however, has found its place thanks to innovations and valuable contributions by experienced Forth community members - Thanks a lot :-)

The GitHub repository has a sister project [eForth for Cheap STM8S Gadgets on Hack-a-Day](https://hackaday.io/project/16097-eforth-for-cheap-stm8s-value-line-gadgets). There are other projects HaD projects and GitHub repositories that use STM8 eForth code (some or listed in [[STM8 eForth Example Code]]).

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