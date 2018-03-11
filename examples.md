some examples [of choices] using examples [of _minimalist_ codes] =]

for all [examples](https://github.com/marcosassis/gamepaduino/tree/master/examples), download and install (unzip into arduino install directory /libraries):
[`gamepad`](https://github.com/marcosassis/gamepaduino)

and then reopen arduino, examples -> gamepad -> __ <-

## N64

### N64 original controller (protocol) read by an arduino compatible board

> [must be](https://github.com/marcosassis/gamepaduino/wiki/N64#compatible-boards) **16MHz** necessarily, and compatible with AVR assembly instructions used

<details>
  <summary>examples: (click to expand)</summary>

* `[sparkfun] pro micro` board (it's "almost an arduino"): version: 16MHz 5V
  * _(when i say my pro micro, you know, i don't have other kind)_
  * refer to [sparkfun](https://www.sparkfun.com/products/12640)
    * lot's of vendors around the world and generic clones (it's open hardware)
    * _(for buying i recommend you do your search, in your context, for best options. be like [julius](https://i.imgflip.com/1yt4fx.jpg), ever.)_
* _to be tested_ with `gamepad` library:
  * `arduino pro mini` board (this is ""official"" arduino): also version: 16MHz 5V
    * this also seems to be compatible
    * _(must be, before i have pro micro, i used other codes in mine and worked, i based this interface on these)_
  * `uno`, `mega`, whatever
  * `ATtiny85` it's a really charming [TODO](https://hackaday.com/2011/10/13/n64-controller-input-using-an-attiny85/) option and sure it'll be done
  * ([i have to test]()) 

</details>


#### lean code example

```C++
#include "N64_gamepad_usb_single.h"
const uint8_t N64_PIN = 3;
N64_hid p1(1, N64_PIN);
void setup() {}
void loop() {
  p1.read();
}
```

#### explanation

as minimalist as this can be (3 commands necessary: 1 include, 1 object creation, 1 read command read in loop)

this IS a **`N64_gamepad` `USB HID` [`-joystick_adapter`](https://github.com/marcosassis/gamepaduino/wiki/N64#use-as-a-joystickgamepad-usb-hid-device-class)**, i.e. a device that _you_ programmed to command and read N64 controller 





* arduino `leonardo` board (this is ""official"" arduino) too seems to be compatible
  * does any friend would like to test this??
  * look at 