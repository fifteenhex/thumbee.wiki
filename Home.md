# Mainline uboot progress

wip

# Mainline kernel progress

* clocks - yup
* interrupts - yup
* gpio - yup
* ethernet - yup - Cadence MACB controller
* memory mapped spi nor - yup, hacky r/o
* rtc - yup
* wdt - yup
* timers - yup
* sar - yup with the caveat that there are some magic numbers
* pwm - sorta - can't get it to actually move
* spi - wip
* i2c - wip
* usb - wip - Seems to be MUSB

* sd host - wip
* crypto - maybe never
* camera - maybe never
* video hw - maybe never

# JTAG



# Hardware findings

The internal bootrom outputs some stuff at 38400 baud before the first IPL switches to 115200 baud. This is why you get some crap in the output before everything else.

Pulling PM_SPI_CK high causes the internal bootrom to complain about initialising NAND. Probably a configuration strap. 

Boot process seems to work like this (based on disassembly of boot rom):

- Do some machine setup in arm
- Jump into the main bootloader logic and switch to thumb in the process
- Setup the UART
- Try to load the IPL via I2C, probably for the mstar debug adapter
- Check the strap pins and either load the IPL via spi or emmc
- It's possible store a signature for IPL somewhere so it can be authenticated. If that's turned on the signature is validated.
- IPL starts in ARM mode
- IPL does some setup and then jumps into the main logic and switches to thumb
- IPL sets up the memory interface and tries to work out how much memory is in the system by writing values and seeing if they stick
- IPL does a memory test.
- IPL loads IPL CUST into DRAM.
- IPL CUST is then responsible for loading uboot.

It should be possible to replace IPL with uboot's SPL.

# Boot rom messages

E:CD - This is normal. Maybe about not detecting an SD card?

# IPL messages

- "Access DRAM fail" - DRAM voltages are probably too low.
- BIST0-xxxx-Fail - DRAM test failed. Power supply no good?