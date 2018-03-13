# [super nintendo] SNES controller interface

for arduino compatible boards




## use

download [`gamepad` library for arduino](https://github.com/marcosassis/gamepaduino), unzip, rename folder to gamepad and move to libraries folder on arduino folder. then open examples SNES_*. now, read this page, have fun, and _please_ feedback me.

> soon i'll provide here more information about **pinout** and **plugging**, as the same for the protocol. but for now you can just google and read the same sources i found, it's _de boa_.

then, here's basically [`"all you have to do"`](https://github.com/marcosassis/gamepaduino/wiki/SNES#all-you-have-to-do) (but you _should_ read this entire page)




### use as a joystick/gamepad USB HID device class

this means that the `pro micro` will be recognized by OS (any) as a device of class HID (Human Interface Device Class), of the USB (and HID) specifications

and happily arduino provide us with [PluggableUSB](https://github.com/arduino/arduino/wiki/pluggableusb-and-pluggablehid-howto) interface, that is included in the default arduino environment.

this is used by this nice [ArduinoJoystickLibrary](https://github.com/MHeironimus/ArduinoJoystickLibrary). someday i'll interface directly from PluggableUSB, but now this library already provides an [adaptor class](https://en.wikipedia.org/wiki/Adapter_pattern) for ArduinoJoystickLibrary. so as the [license](https://github.com/MHeironimus/ArduinoJoystickLibrary/blob/master/LICENSE) is the same, and one can easily download this from arduino built in library manager (this is almost [all you have to do](https://github.com/marcosassis/gamepaduino/wiki/SNES#all-you-have-to-do)), this file is already included in `gamepad_joystick_adapter.h`

**if you don't want** to use the usb joystick capabilities of your board (or it doesn't have them, a pity), you still can use this nice SNES controller interface (soon it'll be tested on an `arduino pro mini`, example and reports here) for inputting commands to your board (you always can control whatever you want with your original oldschool gamepad). see [here](https://github.com/marcosassis/gamepaduino/wiki/dependencies#general) for considerations. as [`gamepad_joystick_adapter` module](https://github.com/marcosassis/gamepaduino/wiki/dependencies#for-gamepad_joystick_adapter-module) is **optional**, if you won't use it, just don't include it.




### setup on emulator(general)

just set buttons by pressing it




## compatible boards

for `SNES_gamepad` class/interface, theoretically, _any arduino compatible board should do_. we use only arduino encapsulated simple commands and the protocol is not costly (see [this](https://github.com/marcosassis/gamepaduino/wiki/SNES#highly-optimized-snes_multiplayer-class) for remarks about SNES multiplayer implementation).

↑ this is for this `SNES_gamepad` [[general use|modules#general]] class / interface / protocol implementation. you always can `read()` then get any `gamepad` inputs states (_or only changes_), and then decide what to do in loop (refer to this link for details). _(~~todo:~~ create [more] and link specific examples about this non OO way to use this library. but **it's already easy**, just refer to this link.)_  _(hey, it's in progress, _look at `*_loop_printer` examples_ for how to print your (any) controller on loop and begin to familiarize yourself with _`gamepad` library_)_

for my [ArduinoJoystickLibrary interface](https://github.com/marcosassis/gamepaduino/wiki/SNES#use-as-a-joystickgamepad-usb-hid-device-class) see [supported boards](https://github.com/MHeironimus/ArduinoJoystickLibrary/wiki/Supported-Boards) of this library




## available pins

any digital pin will work for this SNES gamepad interface




## multiplayer

examples -> gamepad -> SNES_usb_multiplayer

please refer to [highly-optimized-snes_multiplayer-class](https://github.com/marcosassis/gamepaduino/wiki/SNES#highly-optimized-snes_multiplayer-class) for details on my protocol implementation

`multiplayer` functionality depends on [LinkedList library](https://github.com/marcosassis/gamepaduino/wiki/dependencies#for-multiplayer-modulefunctionality). please read 
instructions and install this library.

`multiplayer` is **turn on by default**. if you don't want to install LinkedList library and don't compile at all this functionality (let's say you have only 1 controller (for now)), you can opt-out multiplayer by define `_GAMEPAD_SINGLEPLAYER` macro before include `gamepad` files. [more details](https://github.com/marcosassis/gamepaduino/wiki/dependencies#for-multiplayer-modulefunctionality)




## all you have to do

to play SNES games with a `pro micro` board (or another `ATmega32U4` based board, as `arduino leonardo`) on your computer

is

* download&install [`gamepad` library for arduino](https://github.com/marcosassis/gamepaduino)
* `USB HID`: if you're willing to use it as a plug and play USB HID joystick/gamepad
  * download&install [ArduinoJoystickLibrary](https://github.com/MHeironimus/ArduinoJoystickLibrary) ([details](https://github.com/marcosassis/gamepaduino/wiki/dependencies#for-gamepad_joystick_adapter-module))
  * open example SNES_usb_*player, plug pins and edit sketch accordingly
* `multiplayer`: if you have more than 1 controller of any kind (and/or plan to _make_ your own)
  * download&install [LinkedList](https://github.com/ivanseidel/LinkedList) ([details](https://github.com/marcosassis/gamepaduino/wiki/dependencies#for-multiplayer-modulefunctionality))
  * this is turn on by default and LinkedList is included internally, do more nothing, just use `multiplayer` class
  * **if you don't** want this module, it's easy to turn it [off](https://github.com/marcosassis/gamepaduino/wiki/SNES#multiplayer)
* _google for information about controller pinout and protocol_ (soon here)
* available at the moment:
  * pins: any DIO
  * IDs: 1,2,3,4 †
* choose your favorite way of testing
  * and playing! i recommend [ZSNES](http://www.zsnes.com/)
  * [setup](https://github.com/marcosassis/gamepaduino/wiki/SNES#setup-on-emulatorgeneral) your controller input
* if your board serial communication LEDs are blinking as you press buttons, it's probably working

† (this turns on USB/HID IDs as `hidReportId=gamepadobj.id+2`. so if you're plugging different boards on same computer with same IDs, they'll conflict.)




## tests made

_os meus controles de SNES são ~~piratão~~paralelos_

todo: report tests made with 4 SNES controllers (analogous to [tests with N64 controllers](https://github.com/marcosassis/gamepaduino/wiki/N64#tests-made), please refer to this link)

todo: decide whether tests with 2 SNES controllers (on 1 pro micro) + 2 N64 controllers (on 1 another pro micro) will be reported here or elsewhere

also refer to history (below)




## history

change log and commentaries


### highly optimized SNES_multiplayer class

> now we're really talking SNES console language, as we read multiple controllers using the same line *and signals* for clock and latch, and reading each bit of all controllers at the same time (and only then clocking controller line)
> 
> SNES controller protocol is not costly for arduino. but with naive implementation of multiplayer (read one after other in a for), on the SNES it caused controllers to be latched N times for each reading cycle (N = number of controllers), since all controllers share the same latch and clock line
> 
> [edit: _that time_ with 4 controllers (and my initial midi interface draft), we noticed some delay. i don't have the 4 controllers anymore, now i have only 2 _and no delay noticeable_]
> 
> [edit: and worst, **in this naive multiplayer cycle, each controller was reported with its state on a different latch/moment.** now all controllers will be latched and clocked/read together (faster), making this a great example of importance of structured interface `multiplayer` (and coherent specializations/derivatives) on this **important semantic and functionality point.** the intent is to make real playing most similar possible to original consoles, working in conjunct with great **open** sources (emulators, arduino code and examples, tutorials, rev.eng. reports, etc).]
> 
> first gametest with 2 controllers on ZSNES was perfect. the reading rate of this example must be way faster than original console. [todo: find sources]
> 
> [[2]](https://github.com/marcosassis/gamepaduino/commit/f2bbe5b437b3df76705ce150e26be7890e32e00f)


### manete de SNES ok

> tests realized with killer instinct on ZSNES (and also Project64, both killers instincts hehe), working great, the same way than with N64 controller: simplest(naïve) implementation
> 
> example added, soon on wiki too (N64 is already available!)
> 
> [[1]](https://github.com/marcosassis/gamepaduino/commit/b6fd9e484cafaaf3299a4d3ae59b31a9a8d6e0fc)