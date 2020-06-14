STM8S "medium" and "high density" devices are quite similar compared with each other, and they some enhanced features compared with STM8S "low density" devices (please refer to [[STM8 Low Density Devices]] for some information on product properties).

It's also noteworthy that the set of peripherals of "medium density" devices is a subset of "high density" device peripherals, register addresses are the same, and the subset of common features is large.

Notable differences are:
* RAM, Flash and EEPROM capacity
* number if UARTS (1 vs. 2)
* CAN controller (or not)

Flash and EEPROM properties were upgraded compared with low density devices:
* read from Flash ROM is possible during EEPROM write cycles
* Flash read wait-states allow 24MHz CPU clock (this is an undocumented for some : "medium density" devices)

More on STM8S and STM8L Medium and High density will follow here in a bit.