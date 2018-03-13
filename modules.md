# `gamepad` library modules and dependencies

each dependency is described on it's respective module. this pages details license terms and lists everything needed to go [full load](#full-load-no-shcheat).


```

todo: insert picture

```



## list of modules


### [`gamepad` library](#general)

> _general obligatory dependencies: **none**_

#### default turn on:

* #### [`multiplayer` functionality](#multiplayer-modulefunctionality)
  * very easy to turn [off](#how-to-opt-out-multiplayer-and-linkedlist-dependency)
  * **_depends_** on this [minimalist] **_external_** module: [LinkedList](#linkedlist)
  *  _max number of players is not limited by this class, but by each specific protocol and modules used_

  
#### `retro game controllers/gamepads interfaces implementations:`

* #### [[N64 controllers|N64]]
  * `singleplayer and multiplayer N64 protocol implementation and interface`
    * **_requires_**: [[AVR running at 16MHz|N64#compatible-boards]]
    * **_pins available_**:
      * _[advanced]:_
        * any _usable_ pin mapped to ATmega's PD register          
          * _(one day we can generalize this for other registers)_
      * **`pro micro` board**:
        * arduino/DIO pins `{2,3,4,6}`
          * so, max number that 1 pro micro can drive is 4 `N64_gamepad`'s, for now
            * > [tested 2 simultaneously]
      * **general `arduino` boards**:
        * arduino/DIO pins `{0,1,2,3,4,5,6,7}`
          * in general arduino boards, digital pins 0..7 correspond to PD bits 0..7
    
* #### [[SNES controllers|SNES]]
  * `singleplayer and multiplayer SNES protocol implementation and interface`
    * **_requires_**: arduino-compatible
    * **_pins available_**: any DIO
      * so, max number of players on 1 board is
        * _theoretically_ unlimited by `gamepad` library, in this sense

      
#### `cool [new] output capabilities for your [retro] gamepad:`

> out-of-the-box adapters

* #### [turn your board into an USB HID gamepad/joystick](#gamepad_joystick_adapter-module)
  * `gamepad_joystick_adapter module`
    * examples -> gamepad -> _with_ usb_hid
    * this is optional, you don't have to include this nor download ArduinoJoystickLibrary if you don't want/can't to go USB
    * **_depends_** on this nice **_external_** module: [ArduinoJoystickLibrary](#ArduinoJoystickLibrary)
      * see [supported boards](https://github.com/MHeironimus/ArduinoJoystickLibrary/wiki/Supported-Boards) of this library
      * **available `gamepad` IDs**
        * for `gamepad_joystick` objects (also `SNES_hid` and `N64_hid` include in this file):
        * IDs: `{1,2,3,4}`
          * this turns on USB/HID IDs as `hidReportId=gamepadobj.id+2`
          * so if you're plugging different boards on same computer with same IDs, they'll conflict





```

todo: UML models (or any other suggestion?)

```




### full load, no sh*cheat

> _this is just a download-link list, see other instructions on wiki if you feel noob._

#### download and install:

* [gamepad](https://github.com/marcosassis/gamepaduino)
  * = this library
    * funny stuff [out-of-the-box](#to-get-stuff-working-these-are-the-main-wiki-pages)
* [LinkedList](https://github.com/ivanseidel/LinkedList)
  * dependency for [functionality](modules#multiplayer-modulefunctionality): `multiplayer`
    * this is **turn on by default**
    * (see [details](#how-to-opt-out-multiplayer-and-linkedlist-dependency) below on how to turn off this you you only have 1 gamepad)
* [ArduinoJoystickLibrary](https://github.com/MHeironimus/ArduinoJoystickLibrary)
  * install this if you can go **USB**
    * an [adaptor](#gamepad_joystick_adapter-module) for this library is provided, so you can turn your `ATmega32U4` based board (such as `pro micro` or `leonardo`) into a **USB HID** device class gamepad/joystik (that's: **plug&play on any computer**)
    * this is **optional**, you only have to include if you want to go USB (but of course.)
* [MIDIUSB](https://www.arduino.cc/en/Reference/MIDIUSB)
  * adaptor + MIDI structured interface is in [[development|tests#new-tests-with-usb-midi]]
* _open examples._



#### to get stuff working these are the main wiki pages:

* everything you need to [[interface N64 controllers|N64]]
* everything you need to [[interface SNES controllers|SNES]]

but see also other wiki stuff on pages menu (on the right-up)).

> if you are wondering now _'why am i here?'_ because you don't have an USB enabled board (or you have, anyway),
> please see [these considerations](#general).
> 
> if you want to understand more in anyway `gamepad` library, please also refer to these same considerations.



## general

you have great functionality out-of-the-box with `gamepad` library bare-bones, such as **physical interfaces with oldschool gamepads** [for now we have nice working [[N64|N64]] and [[SNES|SNES]] controllers interfaces, both multiplayer].

but with some third party libraries[†](#if-youre-not-feeling-so-noob) the game goes crazy!! as an example, if you install [ArduinoJoystickLibrary](#for-gamepad_joystick_adapter-module), you can open examples -> gamepad -> *_usb_multiplayer (N64 and SNES out-of-the box) and that is it. with very few lines of code, some wiring [no, please don't cut these precious relics] and an emulator, just that, and you'll probably have a great experience already. and most important: you can mod everything! **it's not another cheap industrial-closed product faded to obsolescence, it's a dynamic thing, a hardware that you can program (easily).**

and this is cool and true not so only for USB enabled boards, since communication with gamepads doesn't require USB capabilities =] (you know, this kind of message is for noobs)

(but _some_ of them may have its own requirements, [[see for e.g.|N64#compatible-boards]].)

so, specifically, _right now_ **out-of-the-box** with-or-without USB:
* you can use the great `buttonset`, `gamepad`, `bit_gamepad` interfaces to access the state and information about your `N64_gamepad` and `SNES_gamepad`
  * you can even access `directional` interface (coherently) through `gamepad::get_dpad(uint8_t i=0)`
    * `SNES_gamepad`has 1 dpad
    * `N64_gamepad` has 2: Dpad(did=0) and Cpad(did=1)
  * _soon_ `analog` interface (available on N64) will be generic
  

> just create object and call `read()` on loop
>
>> (this is a mantra about this library.)

~~_soon_~~ [todo more] specific examples about how to use these methods in loop, but you can see these respective files and hope **it'll be really easy to understand how to query about button state or changing**. _(hey, it's in progress, _look at `*_loop_printer` examples_ for how to print your (any) controller on loop and begin to familiarize yourself with _`gamepad` library_)_

_there's also a [[totally experimental|tests#new-tests-with-usb-midi]] USB MIDI output/interface (also as an `out-of-the-box controller->MIDI commands` `adapter` for both [multiplayer] SNES and N64 gamepads) going on. (with N64 analog stick we can pitch-bend...). i'm calling this kind of thing `x-area` now, be warned, it's **absurdly cool** but work in progress_

> **latency** that is perceptible **is not acceptable**.



### thanks

this library, specially the physical interfaces, is also thanks to many references found online: I just re-wrote the codes (by following protocol descriptions/pseudo-code, other arduino codes and other sources), **some nice people did all the job of reverse engineering all these things.** and then come all this knowledge collectively build along many cycles of collaborations, code writings and re-writings, projects and tutorials spread along the web. thank you very much.

#### if you're not feeling so noob

† **and**: how about your own interface for `gamepad` library!? if you're interested, please tell me, sure we can collaborate. the idea is that with a nice unique interface, it'll be easier and pleasanter to make other protocols, so to be used the same way.


```

todo: take and include photos / nice media

```



## `multiplayer` module/functionality

`multiplayer` is turn on by default.

this is [how to turn out](#how-to-opt-out-multiplayer-and-linkedlist-dependency) (really easy).

it depends only on this external module:

* **LinkedList**: see details below

### LinkedList

for `multiplayer` functionality, you have to download&install [LinkedList](https://github.com/ivanseidel/LinkedList) and agree to **LinkedList**'s license [terms](https://github.com/ivanseidel/LinkedList/blob/master/LICENSE.txt), which is **MIT License**:

> A short and simple permissive license with conditions only requiring preservation of copyright and license notices. Licensed works, modifications, and larger works may be distributed under different terms and without source code.

LinkedList file is included internally on `multiplayer` class, so just install it and use the concrete multiplayer classes provided with library ([adv] or do your own, for your gamepad). this library is super light and this data structured is just essential.

#### how to **opt-out** `multiplayer` (and LinkedList dependency):

* to **opt-out** (turn off, don't compile neither include) `multiplayer` functionality _throughout_ `gamepad` library you have to define `_GAMEPAD_SINGLEPLAYER` _before_ include `gamepad` files, as exampled in `*_gamepad_usb_single.h` files.


```

todo: include multiplayer photos

```




## `gamepad_joystick_adapter` module

this is **optional**, you don't have to include `gamepad_joystick_adapter.h`(that includes `Joystick.h`) nor download ArduinoJoystickLibrary if you don't want to go USB.

each different gamepad model should have its concrete adaptor, so user can just plug their gamepad to their board and ready-to-play retro games on computer. see [[N64|N64#use-as-a-joystickgamepad-usb-hid-device-class]] and [[SNES|SNES#use-as-a-joystickgamepad-usb-hid-device-class]] examples (more to come / please contribute).

`gamepad_joystick` template class is an _adaptor project pattern_ class created to allow use `gamepad` library's structured interface in conjunct with functionality provided by: 

* **ArduinoJoystickLibrary**: library is included internally, do more nothing, just use this adaptor class or derivatives. see details below

### ArduinoJoystickLibrary

... so, you have to download&install it and agree to [ArduinoJoystickLibrary](https://github.com/MHeironimus/ArduinoJoystickLibrary)'s license [terms](https://github.com/MHeironimus/ArduinoJoystickLibrary/blob/master/LICENSE), which is **GNU Lesser General Public License v3.0**:

> Permissions of this copyleft license are conditioned on making available complete source code of licensed works and modifications under the same license or the GNU GPLv3. Copyright and license notices must be preserved. Contributors provide an express grant of patent rights. However, a larger work using the licensed work through interfaces provided by the licensed work may be distributed under different terms and without source code for the larger work.

```

todo: include photo

```



## files redistributed in library

some utils. you don't have to install these, since when you download library they are already included in subfolders. but you have to agree to terms.

### Loki

* Loki's minimalist `STATIC_CHECK` is helpful with some template classes that deals with static allocated resources
* _(maybe also other files, i will list here)_

```
// The Loki Library
// Copyright (c) 2001 by Andrei Alexandrescu
// This code accompanies the book:
// Alexandrescu, Andrei. "Modern C++ Design: Generic Programming and Design 
//     Patterns Applied". Copyright (c) 2001. Addison-Wesley.
// Permission to use, copy, modify, distribute and sell this software for any 
//     purpose is hereby granted without fee, provided that the above copyright 
//     notice appear in all copies and that both that copyright notice and this 
//     permission notice appear in supporting documentation.
// The author or Addison-Wesley Longman make no representations about the 
//     suitability of this software for any purpose. It is provided "as is" 
//     without express or implied warranty.
```

> i emphatically recommend this book. 