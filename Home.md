## About this Wiki
This Wiki provides information on how to use Dr. C.H. Ting's [[eForth|http://www.forth.org/eforth.html]] demo for STM8S Discovery on STM8SF003F3 based commodity boards with the SDCC tool chain. 

There is information on the following topics:
 
* Practical [[STM8S eForth Programming]]
* [[STM8S eForth Compile to Flash]] In Application Programming feature
* [[STM8S eForth Background Task]] operation
* [[STM8S Value Line Gadgets]]
* general [[STM8S Programming]], covers C and assembly programming with SDCC

The repository is accompanied by a [project on hackaday.io](https://hackaday.io/project/16097-eforth-for-cheap-stm8s-value-line-gadgets), where progress is tracked and additional information is available.

## About Forth
[[Forth|http://www.forth.org/]], and stm8ef.asm are the work of [[Charles H. Moore|https://en.wikipedia.org/wiki/Charles_H._Moore]], [[Bill Muench|http://www.greenarraychips.com/home/about/bios.html]], and [[Dr. C.H. Ting|http://www.ultratechnology.com/people.htm#Ting]]. My contributions are limited to bug fixes, adding some features (e.g. simple concurrent background operation), and making it more accessible to a new generation of users.

There are many resources on Forth available. Some of the most notable are:

* Leo Brodie's book [[Thinking Forth|http://thinking-forth.sourceforge.net/]],
* scans of past issues of the magazine [[Forth Dimensions|http://www.forth.org/fd/contents.html]]
* some issues of [[Forthwrite, the FIG UK Magazine|http://www.figuk.plus.com/articles/]], or 
* publications by the German [[Forth-Gesellschaft e.V.|https://www.forth-ev.de/]] (in German).

## About eForth
eForth is a notable implementation of Forth based on a set of just 30 core words written in assembly language. Higher level Forth words, as well as interpreter and compiler, are implemented using these core words (Forth written in Forth). 

eForth exists for many µCs and µPs, and is [[well documented|http://www.exemark.com/FORTH/eForthOverviewv5.pdf]]. The port of [[eForth to the STM8S Discovery|http://www.forth.org/svfig/kk/07-2010.html]] was based on a 68HC11 eForth implementation.