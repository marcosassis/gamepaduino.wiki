some examples of examples =]

for all examples, download and install (unzip into arduino install directory /libraries):
[`gamepad`](https://github.com/marcosassis/gamepaduino)

and reopen arduino, examples -> gamepad -> __ <-

## N64

### N64 original controller (protocol) read by an arduino compatible board

> must be **16MHz** necessarily, and compatible with AVR assembly instructions used

```C++
#include "N64_gamepad_usb_single.h"
const uint8_t N64_PIN = 3;
N64_hid p1(1, N64_PIN);
void setup() {}
void loop() {
  p1.read();
}
```

as minimalist as this can be (3 commands necessary: 1 include, 1 object creation, 1 read command read in loop)

it's a `N64_gamepad` USB HID `-joystick_adapter (https://github.com/marcosassis/gamepaduino/wiki/N64#use-as-a-joystickgamepad-usb-hid-device-class)

