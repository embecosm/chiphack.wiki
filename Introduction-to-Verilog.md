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

Since everything runs all the time, we use 'states' to determine when to evaluate an input signal and when to change an output. All but the very basic HDL code has '[finite state machines](http://en.wikipedia.org/wiki/Finite-state_machine)' that control the behaviour of the design.

![state machine](http://upload.wikimedia.org/wikipedia/commons/thumb/9/9e/Turnstile_state_machine_colored.svg/500px-Turnstile_state_machine_colored.svg.png)
<br><sub>[source: http://en.wikipedia.org/wiki/File:Turnstile_state_machine_colored.svg]</sub>

```
reg state

parameter LOCKED=1'b0, UNLOCKED = 1'b1;

always @(posedge CLOCK) begin
  case (state)
    LOCKED:   begin 
                if (coin == 1'b1)
                  state <= UNLOCKED
              end
    UNLOCKED: begin
                if (push == 1'b1)
                  state <= LOCKED
              end
  endcase
end
```
<sub>* this snippet is a good start, but more is needed for a robust design</sub>

Finite state machines can have many, quite complicated, states, so it's good practice to _draw a state diagram on paper_ before starting to code! A concise intro to FSMs in Verilog is [here](http://www.asic-world.com/tidbits/verilog_fsm.html).

## The flow

![Development flow](http://dangerousprototypes.com/wp-content/media/2011/07/fpgaproj-flow_-W4901.jpg)

## When things don't work

Ask yourself
* Is it working in simulation?
* Is the clock working and reaching the logic?
* Is my logic still there?

_Don't freak out if you get a gazillion warnings; it's perfectly normal in this world of FPGA tools!_

Other than searching for the error message, http://electronics.stackexchange.com or http://stackoverflow.com are good places to find and ask questions.

## Excercises 

### Fully hand-held examples

#### Example 1 -- hello world!

Create a lower frequency clock from the main 50 MHz clock and output a pattern on the LEDs

#### Example 2 -- interactive

Create a single pulse of a particular clock period from an incoming pushbutton signal

### Semi hand-held example -- logic 

Do one or both of the following

#### Example 3 -- Fibonacci

Output a [Fibonacci](http://en.wikipedia.org/wiki/Fibonacci_number) number update on the LEDs (in binary) whenever ```KEY1``` is pressed. Reset the pattern when ```KEY0``` is pressed. When the Fibonacci number exceeds what can be displayed on the LEDs, display a unique pattern (such as blinking all LEDs multiple times) on the LEDs, then reset.

Hints:
* Create a state diagram on paper before coding

#### Example 4 -- padlock

Using the switches, LEDs and pushbuttons, implement a 4-bit 4-gidit lock. Each combination digit is entered using the switches and a press of ```KEY1```. A pattern should let the user know whether the combination succeeded or failed. (Watch out for insecure implementations!) Extra credit for locking the interface after three wrong attempts. Super extra credit for allowing the user to re-set the initial combination after a successful entry.

Hints:
* Start by connecting the each switch to an LED and see if it turns on/off when the switch is moved positions
* Create a state diagram on paper before coding

### On your own!

Create a 4-bit [arithmetic logic unit](http://en.wikipedia.org/wiki/Arithmetic_logic_unit) (ALU) using the LEDs, pushbutton and switches. The ALU should support addition, subtraction, multiplication, and division of 4-bit numbers.

### Advanced

Choose a DE0-nano peripheral of your choice and write a driver for it. UART may be simplest (implement transmit first), though implementing basic I2C and SPI functionality is also doable. Be creative!
