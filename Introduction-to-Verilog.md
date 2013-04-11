# Introduction to Verilog

![flip flop](http://upload.wikimedia.org/wikipedia/commons/c/c6/R-S_mk2.gif)
<br><sub>[source: http://en.wikipedia.org/wiki/File:R-S_mk2.gif]</sub>

## Verilog is an **HDL**

**H**ardware

**D**escription

**L**anguage

We use Verilog to _describe_ hardware 

(Other languages exist, like VHDL; no serious designer uses schematic entry)

## Building blocks

### Wires

Wires connect logic elements, and have no memory

### Edge triggered flip-flop / register

![flip flop](http://upload.wikimedia.org/wikipedia/commons/5/52/D-Type_Flip-flop_with_CE.svg)

Elementary single bit memory unit

(Latches are considered harmful)

### Lookup table (LUT)

Elementary logic unit

### RAM/ROM

"Large" memory blocks

## What if I told you...

![What if I told you... that there is no main()](http://generatormeme.com/media/created/atdmab.jpg)
<br><sub>[source: http://generatormeme.com/meme/atdmab#.UWHJ1cqbXAU]</sub>

That there is no main()?!

_Everything_ runs concurrently

Think _left to right_, not top to bottom

## To block or not to block?

Blocking assignment:
```
b = a;
c = b;
```

Non-blocking assignment:
```
b <= a;
c <= b;
```

_Always use non-blocking assignments!_
(unless it's in a testbench)

## Be sync'd

FPGA code is almost always synchronous, which means that events only happen on clock edges.

_Always think about the clock_; nothing happens without it

## The flow

![Development flow](http://dangerousprototypes.com/wp-content/media/2011/07/fpgaproj-flow_-W4901.jpg)

## When things don't work

Ask yourself
* Is it working in simulation?
* Is the clock working and reaching the logic?
* Is my logic still there?

_Don't freak out if you get a gazillion warnings; it's perfectly normal in this world of FPGA tools!_

Other than searching for the error message, http://electronics.stackexchange.com or http://stackoverflow.com are good places to find and ask questions.

## By example

-- describe first example