The following page will outline the tools required to be installed on a user's system to run the OpenRISC-related components of the workshop.

Note that the system must be a relatively recent Linux distribution. The examples given use the Aptitude (apt-get, etc.) package manager in Ubuntu. Substitute those commands for those of your distro.

# Required components

The following are the required components:

* The OpenRISC GNU tool chain (bare-metal, newlib-based, `or1k-elf-`)
* The **_FuseSoC_** development environment
* Icarus Verilog and GTKWave
* The Altera Quartus tools (for synthesis, board programming)
* OpenOCD debug proxy

# Installing the required components

It is recommended this process is performed completed before attempting any part of the process, as, for instance, the SoC development environment depends on all tools being available.

For these examples, we will use the directory `$HOME/or1k`

## General system tools

It is recommended the following development tools and libraries are installed. They will be necessary for various parts of the flow.

Under Ubuntu, apt-get the following:

> sudo apt-get -y install build-essential make gcc g++ flex bison patch texinfo libncurses5-dev libmpfr-dev libgmp3-dev libmpc-dev libzip-dev python-dev libexpat1-dev libftdi-dev libtool autoconf libftdi-dev subversion libelf-dev elfutils

## OpenRISC GNU tool chain precompiled for 32-bit Linux

[or1k-elf- toolchain built in April 2013 from github sources (150MB)] (https://www.dropbox.com/s/hm3xl2ex9sn55jr/or1k-toolchain.tar.bz2)

Extract this under `/opt` to create the directory `or1k-toolchain`.

Then run the following to add the executables to your $PATH:

> echo "\# OpenRISC tool chain path" >> ~/.bashrc

> echo "export PATH=\$PATH:/opt/or1k-toolchain/bin" >> ~/.bashrc

## OpenRISC GNU tool chain from  source

These instructions are as per the [project's GNU tool chain page ](http://opencores.org/or1k/OpenRISC_GNU_tool_chain#Newlib_toolchain_.28or1k-elf.29) on [OpenCores] (http://opencores.org/or1k).

What is required first is a copy of the tool chain source. There are two repositories - one for GCC (called `or1k-gcc`) and one for the rest of the GNU tools and libraries (binutils, GDB, newlib, called `or1k-src`). We must get the entirety of both.

You will need to download the repositories as a zip file OR use git.

Download zip files (save into `$HOME/or1k`):

[or1k-src](https://github.com/openrisc/or1k-src/archive/or1k.zip)

[or1k-gcc](https://github.com/openrisc/or1k-gcc/archive/or1k.zip)

... and unzip into the `$HOME/or1k` directory, making 2 directories `or1k-src-or1k/` and `or1k-gcc-or1k/`

Rename those directories to be without the trailing `-or1k` so

> mv or1k-src-or1k or1k-src

> mv or1k-gcc-or1k or1k-gcc

**_or_**

git clone:

> mkdir $HOME/or1k && cd $HOME/or1k

> git clone git://github.com/openrisc/or1k-src.git

> git clone git://github.com/openrisc/or1k-gcc.git


Once the source trees are in place, we will build.

We will install the tool chain into `/opt/or1k-toolchain`. Make sure that directory is writeable eg.:

> sudo mkdir /opt/or1k-toolchain

> sudo chown $USER /opt/or1k-toolchain

The following commands will build the tool chain (starting in the `$HOME/or1k` directory):

> \# First add the tool chain path to the shell's PATH variable (it's likely this directory won't exist yet but it will be created during the course of the install process)

> export PATH=$PATH:/opt/or1k-toolchain/bin

> \# Build the first set of tools, binutils etc.

> \# NOTE: on 32-bit machines --disable-werror is needed due to an enum acting as bit mask is considered signed

> mkdir bld-or1k-src bld-or1k-gcc

> cd bld-or1k-src

> ../or1k-src/configure --target=or1k-elf --prefix=/opt/or1k-toolchain --enable-shared 
> --disable-itcl --disable-tk --disable-tcl --disable-winsup --disable-libgui --disable-rda 
> --disable-sid --disable-sim --disable-gdb --with-sysroot --disable-newlib --disable-libgloss --disable-werror

> make

> make install

> \# Build gcc

> cd ../bld-or1k-gcc

> ../or1k-gcc/configure --target=or1k-elf --prefix=/opt/or1k-toolchain --enable-languages=c 
> --disable-shared --disable-libssp

> make

> make install

> \# build newlib and gdb (without or1ksim in this case)

> cd ../bld-or1k-src

> ../or1k-src/configure --target=or1k-elf --prefix=/opt/or1k-toolchain --enable-shared --disable-itcl 
> --disable-tk --disable-tcl --disable-winsup --disable-libgui --disable-rda --disable-sid 
> --enable-sim --disable-or1ksim 
> --enable-gdb  --with-sysroot --enable-newlib --enable-libgloss --disable-werror

> make

> make install

> \# build gcc again, this time with newlib

> cd ../bld-or1k-gcc

> ../or1k-gcc/configure --target=or1k-elf --prefix=/opt/or1k-toolchain --enable-languages=c,c++ --disable-shared --disable-libssp --with-newlib

> make

> make install

Finally, we will want to run the following to put this path in our `.bashrc` file:

> echo "\# OpenRISC tool chain path" >> ~/.bashrc

> echo "export PATH=\$PATH:/opt/or1k-toolchain/bin" >> ~/.bashrc


## Altera Quartus tools

These are simply downloaded and installed, but take a long time!

You will want to download the [Quartus II Web Edition](https://www.altera.com/download/software/quartus-ii-we).

It is recommended using the _download manager_ program as it allows you to select exactly what to install.

Visit the [Altera Quartus II Web Edition site] (http://dl.altera.com/?edition=web) and download the latest version for Linux. A the time of writing this was version 13.1 and the rest of the set up guide will assume that.

*Once downloaded, run the installer (there's a quick-start guide available on the Altera page near the download link).
* Choose a destination directory of wherever you like, however this guide will assume `/opt/altera/13.1`
* In the _Products_ window expand the `Device Families` tree and tick the `Cyclone IV E` box - this is the family present on the DE0 Nano.
* (Optional) Deselect the  `Modelsim-Altera Starter Edition (Free)` as it's big and we won't be using it.
* Continue through and have it install.

When it's done, use the following to export the Altera tools to your $PATH:

> echo "\# Altera Quartus tools path" >> ~/.bashrc

> echo "export ALTERA_PATH=/opt/altera/13.1" >> ~/.bashrc

> echo "export PATH=\$PATH:\$ALTERA_PATH/quartus/bin" >> ~/.bashrc

### Icarus Verilog and GTKWave

These are both open source projects, and should be installable via any modern Linux distributions package management system. Under Ubuntu it's as easy as

> sudo apt-get install iverilog gtkwave

Otherwise see [this guide](http://iverilog.wikia.com/wiki/Installation_Guide) on installing Icarus Verilog.

Or see [GTKWave's homepage](http://gtkwave.sourceforge.net/) to get source for it.

### OpenOCD

OpenOCD is the debug proxy we'll use to talk to the board over JTAG.

Download the source to $HOME/or1k with

> git clone https://github.com/openrisc/openOCD.git

Go into the OpenOCD directory and, the very first time, you must bootstrap it:

> ./bootstrap

You may need to install `libtool` and `autoconf` via your package manager to run this bootstrap process.

Once that is finished, configure and compile it:

> ./configure --enable-usb_blaster_libftdi --enable-adv_debug_sys --enable-altera_vjtag --enable-maintainer-mode

> make

You can run `make install` if you like, too.

### FuseSoC

The SoC development tool is next.

Clone this from the github repository into $HOME/or1k

> git clone https://github.com/olofk/fusesoc.git

Once cloned go into `fusesoc` and run the following commands

 > autoreconf -i

 > ./configure && make

 > make install

### orpsoc-cores

The OpenRISC set of configurations for FuseSoC to work with needs to be downloaded next.

Clone this from the github repository into $HOME/or1k

> git clone https://github.com/openrisc/orpsoc-cores.git

and that's it!