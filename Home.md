# Mainline uboot progress

wip

# Mainline kernel progress

* clocks - yup
* interrupts - yup
* gpio - yup
* ethernet - yup - Cadence MACB controller
* memory mapped spi nor - yup, hacky r/o

* usb - wip - Seems to be MUSB
* spi - wip
* i2c - wip
* sd host - wip
* crypto - maybe never
* camera - maybe never
* video hw - maybe never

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
- IPL runs and should load the IPL CUST somehow.
- IPL CUST is then responsible for loading uboot.

It should be possible to replace IPL with uboot's SPL.

# IPL messages

- "Access DRAM fail" - DRAM voltages are probably too low.