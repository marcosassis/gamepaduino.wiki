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
```
                ___    |<->| 12us   
data latch  ___|   |___________________________________________________________________
            _________   _   _   _   _   _   _   _   _   _   _   _   _   _   _   _   ___
data clock           |_| |_| |_| |_| |_| |_| |_| |_| |_| |_| |_| |_| |_| |_| |_| |_| 
                ___                                                                 ___
serial data ___|   | B | Y |sel|sta|up |do |le |ri | A | X | L | R | ? | ? | ? | ? |
                  
```
> | | B | Y | select | start | up | down | left | right | A | X | L | R | ? | ? | ? | ? |
> | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
> | clock cycle | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 

#### example

B and select pressed

```
                ___      
data latch  ___|   |_________________...
            _________   _   _   _   _   
data clock           |_| |_| |_| |_| ... 
                ___     ___     _____...
serial data ___|   |___|   |___|
                   |<->| 12us 
                  
```



## biblio

[Super Nintendo Entertainment System: pinouts & protocol](https://gamefaqs.gamespot.com/snes/916396-super-nintendo/faqs/5395) 1996 [gamefaqs](https://gamefaqs.gamespot.com/snes/916396-super-nintendo/faqs)

[Hardware Report - Thomas D](http://homepages.inf.ed.ac.uk/group/sli_archive/slip0809_c/s0569996/index.html) 2008