## STM8 Development tools
My goal is programming STM8S003F3 devices in eForth, but one has to bring Dr. C.H. Ting's to the device first, and also bring interactively developed Forth code into the flash ROM later. 

Most tools for STM8 (like the *free to use* [ST STM8 Assembler](http://www.st.com/content/ccc/resource/technical/document/user_manual/b8/61/d0/68/83/82/4f/2b/CD00056470.pdf/files/CD00056470.pdf/jcr:content/translations/en.CD00056470.pdf)) only work on Windows. As this is supposed to be a hobby project, I won't use any of them here (installing Windows for the sake of programming a µC isn't fun).

### SDCC

Most examples for the STM8 controller family are in a (commercial) C variant. The FOSS SDCC tool chain offers support for STM8, and other 8-bit µCs. The code generation isn't great, but it's rather well documented, and what's not documented one can read from the source code. That's what I did to learn how to combine C with assembler modules.

The SDCC docs are [here](http://sdcc.sourceforge.net/doc/sdccman.pdf).

The STM8 variant of the SDCC tool suite isn't the best documented. One notable difference is the hard-coded startup (function `stm8_genInitStartup` in `/sdcc/src/stm8/main.c`), which in SDCC V3.6.0 also appears to have an *off-by-one* bug. 

However, the linker also generates interrupt vectors from declarations in `main.c`, and by using SDCC, not stand-alone ASxxxx as a platform, C code "mix-and-merge" is possible.


### SDCC: using the Assembler

The SDCC tool chain uses a rather outdated fork of [ASxxxx Cross Assemblers](http://shop-pdp.net/ashtml/asxxxx.htm) V1.7x as a part of the code generation chain. Due to long lasting licensing concerns, the ASXXXX fork is now very much outdated, and even after resolution of the concerns the fork seems to be so heavily out of sync that plans to update SDCC to ASXXXX V4.x look all but abandoned (ASXXXXX has moved on to V5.x in the meantime).

There is nothing wrong with the latest version (V5.x) of the ASxxxx suite, which supports many µCs  and µPs, and which offers powerful features (e.g. macros, paging support). However, the set of directives differs a lot from the standard ST assembler, and the original `stm8ef.asm` code had to be converted from ST assembler to ASxxxx syntax with the help of an AWK script.

Furthermore, the integration of SDASSTM8 into SDCC is very rough, and the tool chain documentation for the MCS51 architecture, which the author claims it is a variant of, doesn't fully apply. I had to analyze the SDCC sources, and to experiments with generated C code to figure out the requirements for code, and Makefile.   

I observed the following: 

* startup code, and linker features are hard coded
* interrupt vectors can only be defined in `main.c`.
* the ASxxxx Cross Assemblers in SDCC are outdated, and SDASSTM8 doesn't digest all of the tests in the ASXXXX tool chain's *tst8.asm* test file (e.g. `RLWA X,A` must be replaced with `RLWA X`, and *Base STM8 Instructions with External symbols* seems to be unsupported).
* conditional assembly with boolean expressions doesn't work as expected (I use arithmetic expressions as a work-around)
* there is no way to passing literals into SDASSTM8 as a command line argument (I now set the include directory search path with the "-I" option as a work-around).

So, I found workarounds for these issues, but in hindsight it would have been easier to abandon the idea of using SDCC for mixing C, assembler, and Forth altogether, using a modern version of ASxxxx instead.

### Simulator
In the SDCC tool chain, there is a simulator. It's documented [here](http://mazsola.iit.uni-miskolc.hu/~drdani/embedded/s51/), but I didn't find the time to test it. 

## Getting to know the SDCC tools chain

Due to the lack of documentation for the SDASSTM8 assembler I used a mix of small test programs and analysis of the SDCC source code to figure out how to use it. 

### The SDCC Assembler and Linker

In SDCC 3.6.0 the assember and linker are a fork of the outdated V2 of the ASSxxxx assembler suite. Both tools are called from with the SDCC compiler main.c as integral part of the optimization & link process. The necessary parameters and intermediate files find no mention in the manual, and I had to read them from `src/stm8/main.c`.

The following procedure will work:

* execute the SDCC led.c test procedure described before, and confirm that all works as expected
* remove all generated files but led.asm, and led.lk
* store the following file as `build.sh`
```
#!/bin/sh
sdasstm8 - -plosgffw $1
sdldstm8 -nf $1.lk
sudo ./stm8flash -c stlinkv2 -p stm8s103f3 -w $1.ihx
```
* run `./build.sh led`, and confirm that the test works as expected

Note:

* led.lk contains the `.area` declarations for `HOME = 0x8000`, and `DATA = 0x0001`.
* the test works fine with `DATA = 0x0000`, the reason for the offset is unknown. It might have something to do with *stack guard*, though.

### Combining C and Assembler

The SDCC manual section *3.2.3 Projects with Multiple Source Files* describes how a main component can be linked with outer object files (the `.rel` output files from the assembler component are the object files in SDCC).

From the `led.c` example below I first created an assembler module with the "clock()" routine using the procedure in the previous section. I observed that `x` contains the function's return value.

## Problems & Solutions

### Install SDCC

```
sdcc -v
SDCC : mcs51/z80/z180/r2k/r3ka/gbz80/tlcs90/ds390/pic16/pic14/TININative/ds400/hc08/s08/stm8 3.6.0 #9615 (Linux)
published under GNU General Public License (GPL)
```

* Install binary sdcc-3.6.0-i386-unknown-linux2.5.tar.bz2 (14.8 MB) from [here](http://sdcc.sourceforge.net/)
* Install GLIBC backport (search for error message)

### Minimal SDCC test: led.c

Patched for an [cheap STM8S103F3 breakout board](http://www.aliexpress.com/wholesale?catId=0&initiative_id=SB_20160702012653&SearchText=stm8s103f3p6+minimum) without crystal:

led.c

```
#include <stdint.h>

#define CLK_DIVR	(*(volatile uint8_t *)0x50c6)
#define CLK_PCKENR1	(*(volatile uint8_t *)0x50c7)

#define TIM1_CR1	(*(volatile uint8_t *)0x5250)
#define TIM1_CNTRH	(*(volatile uint8_t *)0x525e)
#define TIM1_CNTRL	(*(volatile uint8_t *)0x525f)
#define TIM1_PSCRH	(*(volatile uint8_t *)0x5260)
#define TIM1_PSCRL	(*(volatile uint8_t *)0x5261)

#define PB_ODR	(*(volatile uint8_t *)0x5005)
#define PB_DDR	(*(volatile uint8_t *)0x5007)
#define PB_CR1	(*(volatile uint8_t *)0x5008)


unsigned int clock(void)
{
	unsigned char h = TIM1_CNTRH;
	unsigned char l = TIM1_CNTRL;
	return((unsigned int)(h) << 8 | l);
}

void main(void)
{
	CLK_DIVR = 0x00; // Set the frequency to 16 MHz

	// Configure timer
	// 1000 ticks per second
	TIM1_PSCRH = 0x3e;
	TIM1_PSCRL = 0x80;
	// Enable timer
	TIM1_CR1 = 0x01;

	PB_DDR = 0x20;
	PB_CR1 = 0x20;

	for(;;)
		PB_ODR = clock() % 1024 < 256 ? 0x20 : 0;
}
```

Source from [here](http://www.colecovision.eu/stm8/S-Discovery%20LED.shtml) with hint about used port from [here](http://www.cnx-software.com/2015/04/13/how-to-program-stm8s-1-board-in-linux/), and missing register addresses from datasheet. 

Compile and flash with:

```
sdcc -mstm8 --std-c99 led.c 
sudo ./stm8flash -c stlinkv2 -p stm8s103f3 -w led.ihx 
```

### Getting stm8flash to work

* sudo apt-get install libusb-1.0-0-dev
* create `/etc/udev/rules.d/99-stlinkv2.rules` with contents `SUBSYSTEM=="usb", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="3748", MODE="0666"`

### Resetting to factory defaults

Error message:

    sudo ./stm8flash -c stlinkv2 -p stm8s103f3 -w led.ihx 
    Determine FLASH area
    Writing Intel hex file 233 bytes at 0x8000... Tries exceeded

Solution: [reset to factory default](https://github.com/vdudouyt/stm8flash/issues/38)

    echo "00 00 ff 00 ff 00 ff 00 ff 00 ff" | xxd -r -p > factory_defaults.bin
    sudo ./stm8flash -c stlinkv2 -p stm8s103f3 -s opt -w factory_defaults.bin

### STM8 16 bit register access

The following behavior is all but well documented in the [STM8S Reference Manual](http://www.st.com/content/ccc/resource/technical/document/reference_manual/9a/1b/85/07/ca/eb/4f/dd/CD00190271.pdf/files/CD00190271.pdf/jcr:content/translations/en.CD00190271.pdf). The bottom line is: check the reference manual first, then code your hardware register access routines.

https://sourceforge.net/p/sdcc/mailman/message/32241127/ 

```
As you know the STM8 is and 8-bit uC, so reading from or writing to 16b peripheral 
registers (SFR) takes place in 2 steps. And I found that the sequence of access 
matters for 16b peripheral registers (SFR), and is different for read and write:
write: byteH+byteL is ok, but byteL+byteH (or word write in C) fails
read: byteL+byteH (and word read in C) is ok, but byteH+byteL fails

I observed this behavior for SDCC v3.4 RC2, and also for Cosmic C-compiler 4.3.7. 
Hope this note helps avoiding bugs, and saving debugging time. 
```

More: 

```
Unfortunately, AFAIK, this is not the same for all 16-bit sfrs.

In particular, some of the timer-related registers we always need to
access the high byte first, followed by the low byte (both on reads
and write):

Examples from the STM8L101:

For the TIM_CNTR register, the high byte must be read first, followed
by the low byte.

For the TIM_AAR register, the high byte must be written first,
followed by the low byte.

But I think it is only the timer registers that are high byte first.
...
If we can, we often want to read / write the low byte first,
since ldw is faster than to ld, and ldw reads / writes the low byte first.
```

### Using delay loops, and time critical code

The STM8S architecture uses a 3-stage pipeline, and the length of instructions varies from 1 to 5 bytes with an average size of 2 bytes. A fetch from Flash gets 32bit (4 bytes) in one clock cycle, filling a prefetch buffer. Because of this the execution time often is independent of the instruction length. However, when the pipeline needs to be flushed, the time for code execution can depends heavily on the location of instructions relative to a 32bit boundary: in close "spin loops" I observed runtime changes of more than 20% when I moved the routine just one byte!

This said, the performance of code in RAM (or in the EEPROM!) is far worse than from Flash, since the code has to be fetched byte-by-byte instead of 32bit at a time. On the bright side, the runtime is independent from the location. rely on the , the same applies.

So, when you test Forth code in RAM, never draw conclusions about its timing performance in Flash! My advise is to always use a hardware timer for writing time critical code for the STM8S!

## STM8S Programming Primers

### Linux Primers

All using the low cost STM8S103F3 breakout board, a low cost ST-LINK V2 clone, SDCC, and [stm8flash](https://github.com/johnkok/stm8flash):

* [How to Program STMicro STM8S $1 Board in Linux](http://www.cnx-software.com/2015/04/13/how-to-program-stm8s-1-board-in-linux/): concentrates on the version of SDCC, and debugging. Some interesting links. 

* [Getting started with stm8 development using free software: Serial output on some cheap STM8S board](http://www.colecovision.eu/stm8/STM8S003F3%20Dev%20Board%20Power%20Input%20Onboard%203V3%20Regulator.shtml): primer concentrates on stm8flash, SDCC and serial communication

* [STM8 Relay board control](http://www.ioko.eu/projects/iot-internet-of-things/stm8-usb-relay-board-control/): RS232 controlled relay board

### Other Primers
* [Blinking LED](http://embedonix.com/articles/embedded-projects/getting-started-with-stm8-development-part-1-blinking-a-led/): IAR workbench, different STM8S103F3 breakout, same ST-LINK V2 clone 

