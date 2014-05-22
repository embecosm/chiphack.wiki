Welcome to the Chip Hack wiki!

## Schedule
_Note that timings are approximate and details subject to change!_

### Saturday 24th May 2014 (10:00-17:00)

Day one will commence with an FPGA primer and introduction to the [Verilog](http://en.wikipedia.org/wiki/Verilog) HDL. Following which participants will learn by example through a series of increasingly complex hands-on projects, starting with a simple LED-based counter which can be incremented and decremented using push buttons. (See [Introduction to Verilog](https://github.com/embecosm/chiphack/wiki/Introduction-to-Verilog).)

### Sunday 25th May 2014 (10:00-16:00)
The morning of day two will be spent implementing a [UART](http://en.wikipedia.org/wiki/Universal_asynchronous_receiver/transmitter) transmitter, and for the more ambitious a UART receiver also if time permits.

In the afternoon there will be an introduction to the [OpenRISC](http://en.wikipedia.org/wiki/OpenRISC) Reference Platform system-on-chip (ORPSoC), and a practical exercise in which participants will program their boards with an ORPSoC configuration and run bare metal code on the processor! (See [OpenRISC SoC on FPGA](https://github.com/embecosm/chiphack/wiki/OpenRISC-SoC-Practical-Session-Instructions).)

The event will close with an introduction to the use of Verilog in creating software models of processor designs that are capable of running programs and having a debugger attached to them.

## Hardware

The workshop will be based around the Altera [DE0-Nano](http://www.altera.co.uk/education/univ/materials/boards/de0-nano/unv-de0-nano-board.html), a highly capable but affordable FPGA development board that features a device with 22,320 logic elements, along with buttons, switches, LEDs, ADC, accelerometer and I/O pins.

It is suggested that participants purchase their own DE0-Nano from a supplier such as [RS Components](http://uk.rs-online.com/web/p/programmable-logic-development-kits/7689039/) or [Farnell](http://uk.farnell.com/terasic-technologies/p0082/ep4ce22f17c6n-de0-nano-dev-kit/dp/2076463). A limited number of boards will be made available by [Embecosm](http://embecosm.com) for those without their own, however, should the majority not bring hardware some may have to work in small groups.

A laptop computer with a USB port will be required.


## Software

If you would like to perform the workshop natively on your machine you will want to download and install the tools below.

* Quartus II Web Edition [(Download)](http://dl.altera.com/?edition=web)
* ModelSim Altera Starter Edition [(Download)](http://dl.altera.com/?product=modelsim_ae#tabs-2)
* OpenRISC 1000 toolchain [(Instructions here)](https://github.com/embecosm/chiphack/wiki/OpenRISC-tools-install)

**Please note that the software should be installed in advance!**

### Virtual machine

If you are not running a native Linux machine and or would prefer not to install these tools there will be a VM image available on the weekend which will have all of this pre-installed. You will want to have the VM software installed on your machine first, though. 

* [See this page for details on preparing for the VM image] (https://github.com/embecosm/chiphack/wiki/Virtual-machine-set-up)