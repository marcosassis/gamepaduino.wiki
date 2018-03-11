# examples

as in this (ultra-easy)novice->->->hardcore(advanced)(not so much though, just have a little less fear) order

or `crtl+f`


## N64

```C++
#include "N64_gamepad_usb_single.h"

const uint8_t N64_PIN = 3;

N64_hid p1(1, N64_PIN);

void setup() {}

void loop() {
  p1.read();
}
```