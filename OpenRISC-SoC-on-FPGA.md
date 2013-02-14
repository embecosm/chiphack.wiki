## Presentation Limits

The topics of soft-core processors on FPGA and the OpenRISC variant provide endless opportunity for educating and demonstrating. I would think we'd like to pick a set of things we can reasonably achieve on the day to explain and demonstrate.

I suggest we limit the presentation to getting people up to speed with compiling ORPSoC (a SoC with the OpenRISC-compliant OR1200 inside) for the DE0 Nano, and putting it on the board and running some basic software. The depth we go to regarding this process depends on the time. Ie. (I think it's useful to understand not only how to use the end product of this project but how to dabble in it, eg. learn how to use the system to configure hardware and software, and then implement it on FPGA. But this can end up being way over people's heads - even to expect experienced developers to take in the various aspects of a fully custom SoC implementation and build system is a bit much.)

Probably what is most interesting is to see a full system in flight, and for people to know that everything underneath it is fully open and hackable.

So how about:

* An introduction to what OpenRISC is and how it's working on FPGA
* a step-by-step demonstration on getting a system on the board
 * can ask them to run the flow themselves but this may take time, so can have pre-prepared .bit files to speed things up
 * programming the FPGA (hopefully well understood due to earlier parts of the workshop)
 * connect via a software debugger (details of this TBD! Maybe need extra hardware ...?)
 * download code, blink LEDs, use some other peripherals on the board (accellerometer?)

Depending on how pre-prepared this is, this could just be a .bit file and a .elf file and people then don't really need to have the entire flow installed, probably just the software tool chain (for GDB to download to the board.... although we can arrange it so even that isn't needed!)

## Existing resources

We did a workshop in Sweden in 2011 which went over several things, but we could present a subset of this.

The page with all of the links to the resources are here: http://opencores.org/or1k/FSCONS2011