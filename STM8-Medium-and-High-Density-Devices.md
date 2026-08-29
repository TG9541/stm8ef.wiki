# About STM8 Chips and Families

STM8S "Medium" and "High Density" devices are quite similar compared with each other, and they some enhanced features compared with STM8S "Low Density" devices (please refer to [[STM8 Low Density Devices]] for some information on product properties).

It's also noteworthy that the set of peripherals of "Medium Density" devices is a subset of "High Density" device peripherals, register addresses are the same, and the subset of common features is large.

Notable differences are:
* RAM, Flash and EEPROM capacity
* number if UARTS (1 vs. 2)
* CAN controller (or not)

Flash and EEPROM properties were upgraded compared with Low Density devices:
* read from Flash ROM is possible during EEPROM write cycles
* A Flash read wait-state allows up to 24MHz CPU clock

In "Medium Density" devices the extra wait state is an undocumented feature. A test revealed that [it works for STM8S005C6T6](https://hackaday.io/project/16097-eforth-for-cheap-stm8s-gadgets/log/172752-stm8s-medium-density-devices-can-have-performance-too) which indicates that it may work for all "Medium Density" devices.

## STM8S Medium Density Devices

For some reason only product line managers and heads of marketing departments will understand a part of STM8S "high density" chips have been placed in the "Performance Line".

The rationale?

Maybe the 24MHz specs (instead of just 16MHz). OK, the datasheet says "0 wait states @ 16MHz). The datasheet promises 20MIPS @ 24MHz. Big deal - for a chip that's considerably more expensive (at low quantities) than an STM32F103CBT6.

On the other hand, if one wants to use an STM8S005C6T6 (about $0.40 @ 10pcs incl. shipping) with an 10MHz internal clock for peripherals, one can't simply use a 20MHz crystal and add that "1 wait state": the data sheet doesn't mention such a feature (the chip is "Value Line", not "Performance Line" after all!

Let's take ST's STM8S datasheets with a grain of salt and quickly typed the following mini-benchmark into an STM8S005C6T6:

```Forth
NVM

: test TIM 100 FOR 
    32000 FOR 
      I DUP * DROP 
    NEXT 
  NEXT TIM SWAP - .
;
RAM
test 6865 ok
```

The code performs 3232101 (101 * 32001) multiplications and measures the execution time in background ticks (at a 5ms interval). The execution time is thus 34.325 s (10.6 µs per iteration).

If we ignore the description "Option byte 7: Reserved" in the datasheet and instead use the description for setting "1 wait state" from the STM8S207 datasheet:

```bash
echo "00 00 ff 00 ff 00 ff 00 ff 00 ff 00 ff 01 fe 00 ff" | xxd -r -p > set_opt7_to_1.bin 
stm8flash -c stlinkv2 -p stm8s103f3 -s opt -w set_opt7_to_1.bin
# Determine OPT area
# Writing binary file 17 bytes at 0x4800... OK
# Bytes written: 17
```

The STM8S005 restarts and we re-run my simple benchmark:

`test 8247 ok`

8247 * 5ms = 41.235s, that's a lot slower (12.74 µs per iteration) a clear sign that the wait state works!

A quick check:

6866 / 8247 * 24 MIPS  = 19.98 MIPS.

So, should someone use a 24MHz crystal and 1 wait state they'd, have a "performant" (20MIPS) "Medium Density" (STM8Sx05) "Value Line" chip.

Note1:

Datasheets of automotive "Medium Density" devices, like [STM8AF6266](https://www.st.com/resource/en/datasheet/stm8af6266.pdf), confirm the wait state bit in the configuration location OPT7. The STM8S family (including the automotive STM8AF) appears to have more line managers than chip designs, but if one is interested in STM8S chip properties, STM8AF datasheets are  a good place for testing assumptions.

There, and in old versions of the [RM0016 STM8AF/STM8S reference manual](https://www.datasheetarchive.com/pdf/download.php?id=0d95c6d03401ac3861ceb4e1ed552e01a8a347&type=P&term=stm8a%2520tmu), one can also uncover what OPT6 and the TMU is all about. Interesting stuff for protection of IP in production systems, but it's unlikely that ir will ever be relevant for hobby projects. One hint anyways: if one doesn't care about TMU one can safely store an arbitrary 8bit value in OPT6 ($480B). 

Note2: 

One thing to test in Low Density devices: while a EEPROM cell exists for configuration byte OPT7 in both Low Density chip variants (commercial STM8S103 and STM8S903, or automotive STM8AF6223 and STM8AF6223A), bit0 doesn't cause a wait state.

##
More on STM8S and STM8L Medium and High density will follow here in a bit.