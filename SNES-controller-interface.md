# SNES Super Nintendo (Super Famicom) controller communication protocol and pinout

## gamepad

### physical interface - connector pins
```
 ________________
| o o o o | o o o )  looking into the controller cable
  1 2 3 4   5 6 7
+5V C L SD  x x GND
```
> 1. +5V
> 2. data clock
> 3. data latch
> 4. serial data
> 5. unused
> 6. unused
> 7. ground

### communication protocol

> Every 16.67ms (or about 60Hz), the SNES CPU sends out a 12us wide, positive
> going data latch pulse on pin 3. This instructs the ICs in the controller
> to latch the state of all buttons internally. Six microsenconds after the
> fall of the data latch pulse, the CPU sends out 16 data clock pulses on
> pin 2. These are 50% duty cycle with 12us per full cycle. The controllers
> serially shift the latched button states out pin 4 on every rising edge
> of the clock, and the CPU samples the data on every falling edge.

> Each button on the controller is assigned a specific id which corresponds
> to the clock cycle during which that button's state will be reported.
> The table in section 4.0 lists the ids for all buttons. Note that
> multiple buttons may be depressed at any given moment. Also note
> that a logic "high" on the serial data line means the button is NOT
> depressed.

> At the end of the 16 cycle sequence, the serial data line is driven low
> until the next data latch pulse. The only slight deviation from this
> protocol is apparent in the first clock cycle. Because the clock is
> normally high, the first transition it makes after latch signal is
> a high-to-low transition. Since data for the first button (B in this
> case) will be latched on this transition, it's data must actually be
> driven earlier. The SNES controllers drive data for the first button
> at the falling edge of latch. Data for all other buttons is driven at
> the rising edge of clock. Hopefully the following timing diagram will
> serve to illustrate this. Only 4 of the 16 clock cycles are shown for
> brevity.



```
                   ____
data latch     ___|    |_______________________________________________________________________
               __________   _   _   _   _   _   _   _   _   _   _   _   _   _   _   _   _______
data clock               |_| |_| |_| |_| |_| |_| |_| |_| |_| |_| |_| |_| |_| |_| |_| |_| 
                   ____                                                                 _______
serial data    ___|    | B | Y |sel|sta|up |do |le |ri | A | X | L | R | ? | ? | ? | ? |
```

## biblio

[Super Nintendo Entertainment System: pinouts & protocol](https://gamefaqs.gamespot.com/snes/916396-super-nintendo/faqs/5395) 1996 [gamefaqs](https://gamefaqs.gamespot.com/snes/916396-super-nintendo/faqs)

[Hardware Report - Thomas D](http://homepages.inf.ed.ac.uk/group/sli_archive/slip0809_c/s0569996/index.html) 2008