# `gamepad` library dependencies

each dependency is described on it's respective module. this pages details license terms and lists everything needed to go full load.

you have great functionality out-of-the-box with `gamepad` library bare-bones, such as physical interfaces with oldschool gamepads [for now we have nice working [n64](https://github.com/marcosassis/gamepaduino/wiki/N64) and [SNES](https://github.com/marcosassis/gamepaduino/wiki/SNES) controllers interfaces, both multiplayer]

but with some third party libraries† the game goes crazy!! 

† (and your own interface for `gamepad` library! if you're interested, please tell me, sure we can collaborate)


## for `multiplayer` module/functionality

`multiplayer` is turn on by default

to **opt-out** (turn off, don't compile neither include) `multiplayer` functionality you have to define `_GAMEPAD_N64_SINGLEPLAYER` as exampled in `*_gamepad_usb_single.h` files

it depends only on this external module:

* LinkedList: you can install via arduino's libraries manager. see details below.

### LinkedList

for `multiplayer` functionality trough `gamepad` library, you have to [download&install](https://github.com/ivanseidel/LinkedList) and agree to **LinkedList**'s license [terms]((https://github.com/ivanseidel/LinkedList/blob/master/LICENSE.txt)), which is **MIT License**:

> A short and simple permissive license with conditions only requiring preservation of copyright and license notices. Licensed works, modifications, and larger works may be distributed under different terms and without source code.


## for `gamepad_joystick_adapter` module

`gamepad_joystick`template class is an _adaptor project pattern_ to allow use `gamepad` library structured interface in conjunct with functionality provided by [ArduinoJoystickLibrary](https://github.com/MHeironimus/ArduinoJoystickLibrary). so.., you have to download&install it and agree to **ArduinoJoystickLibrary**'s license [terms]((https://github.com/MHeironimus/ArduinoJoystickLibrary/blob/master/LICENSE)), which is **GNU Lesser General Public License v3.0**:

> Permissions of this copyleft license are conditioned on making available complete source code of licensed works and modifications under the same license or the GNU GPLv3. Copyright and license notices must be preserved. Contributors provide an express grant of patent rights. However, a larger work using the licensed work through interfaces provided by the licensed work may be distributed under different terms and without source code for the larger work.





