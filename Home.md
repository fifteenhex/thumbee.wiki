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