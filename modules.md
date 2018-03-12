# `gamepad` library modules and dependencies

each dependency is described on it's respective module. this pages details license terms and lists everything needed to go [full load](https://github.com/marcosassis/gamepaduino/wiki/dependencies#full-load-no-shcheat).




### full load, no sh*cheat

_this is just a download-link list, see other instructions on wiki if you feel noob._

#### download and install:

* [gamepad](https://github.com/marcosassis/gamepaduino)
  * = this library
    * funny stuff [out-of-the-box](https://github.com/marcosassis/gamepaduino/wiki/dependencies#to-get-stuff-working-these-are-the-main-wiki-pages)
* [LinkedList](https://github.com/ivanseidel/LinkedList)
  * dependency for [functionality](https://github.com/marcosassis/gamepaduino/wiki/dependencies#multiplayer-modulefunctionality): `multiplayer`
    * this is **turn on by default**
    * (see [details](https://github.com/marcosassis/gamepaduino/wiki/dependencies#how-to-opt-out-multiplayer-and-linkedlist-dependency) below on how to turn off this you you only have 1 gamepad)
* [ArduinoJoystickLibrary](https://github.com/MHeironimus/ArduinoJoystickLibrary)
  * install this if you can go **USB**
    * an [adaptor](https://github.com/marcosassis/gamepaduino/wiki/dependencies#gamepad_joystick_adapter-module) for this library is provided, so you can turn your `ATmega32U4` based board (such as `pro micro` or `leonardo`) into a **USB HID** device class gamepad/joystik (that's: **plug&play on any computer**)
    * this is **optional**, you only have to include if you want to go USB (but of course.)
* [MIDIUSB](https://www.arduino.cc/en/Reference/MIDIUSB)
  * adaptor + MIDI structured interface is in [development](https://github.com/marcosassis/gamepaduino/wiki/tests#new-tests-with-usb-midi)
* _open examples._



#### to get stuff working these are the main wiki pages:

* everything you need to [interface N64 controllers](https://github.com/marcosassis/gamepaduino/wiki/N64)
* everything you need to [interface SNES controllers](https://github.com/marcosassis/gamepaduino/wiki/SNES)

but see also other wiki stuff on pages menu (on the right-up)).

> if you wonder why you're here because you don't have an USB enabled board, please see [these considerations](https://github.com/marcosassis/gamepaduino/wiki/dependencies#general).
> 
> if you want to understand more in anyway `gamepad` library, please also refer to same considerations



## general

you have great functionality out-of-the-box with `gamepad` library bare-bones, such as **physical interfaces with oldschool gamepads** [for now we have nice working [N64](https://github.com/marcosassis/gamepaduino/wiki/N64) and [SNES](https://github.com/marcosassis/gamepaduino/wiki/SNES) controllers interfaces, both multiplayer].

but with some third party libraries[†](https://github.com/marcosassis/gamepaduino/wiki/dependencies#if-youre-not-feeling-so-noob) the game goes crazy!! as an example, if you install [ArduinoJoystickLibrary](https://github.com/marcosassis/gamepaduino/wiki/dependencies#for-gamepad_joystick_adapter-module), you can open examples -> gamepad -> *_usb_multiplayer (N64 and SNES out-of-the box) and that is it. with very few lines of code, some wiring [no, please don't cut these precious relics] and an emulator, just that, and you'll probably have a great experience already. and most important: you can mod everything! **it's not another cheap industrial-closed product faded to obsolescence, it's a dynamic thing, a hardware that you can program (easily).**

and this is cool and true not so only for USB enabled boards, since communication with gamepads doesn't require USB capabilities =] (you know, this kind of message is for noobs)

but _some_ of them may have its own requirements, [see for e.g.](https://github.com/marcosassis/gamepaduino/wiki/N64#compatible-boards).

so, specifically, right now **out-of-the-box** with-or-without USB:
* you can use the great `buttonset`, `gamepad`, `bit_gamepad` interfaces to access the state and information about your `N64_gamepad` and `SNES_gamepad` _(for now)_
  * you can even access `directional` interface (coherently) through `gamepad::get_dpad(uint8_t i=0)`
    * `SNES_gamepad`has 1 dpad
    * `N64_gamepad` has 2: Dpad(did=0) and Cpad(did=1)
  * _soon_ `analog` interface (available on N64) will be generic
  
_soon_ specific examples about how to use these methods in loop, but you can see these respective files and hope it'll be really easy to understand how to query about button state or changing.

> just create object and call `read()` on loop

 (this is a mantra about this library).

### thanks

this library, specially the physical interfaces, is also thanks to many references found online: I just re-wrote the codes (by following protocol descriptions/pseudo-code, other arduino codes and other sources), **some nice people did all the job of reverse engineering all these things.** and then come all this knowledge collectively build along many cycles of collaborations, code writings and re-writings, projects and tutorials spread along the web. thank you very much.

#### if you're not feeling so noob

† **and**: how about your own interface for `gamepad` library!? if you're interested, please tell me, sure we can collaborate. the idea is that with a nice unique interface, it'll be easier and pleasanter to make other protocols, so to be used the same way.


```

todo: take and include photos / nice media

```



## `multiplayer` module/functionality

`multiplayer` is turn on by default.

this is [how to turn out](https://github.com/marcosassis/gamepaduino/wiki/dependencies#how-to-opt-out-multiplayer-and-linkedlist-dependency) (really easy).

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

each different gamepad model should have its concrete adaptor, so user can just plug their gamepad to their board and ready-to-play retro games on computer. see [N64](https://github.com/marcosassis/gamepaduino/wiki/N64#use-as-a-joystickgamepad-usb-hid-device-class) and [SNES](https://github.com/marcosassis/gamepaduino/wiki/SNES#use-as-a-joystickgamepad-usb-hid-device-class) examples (more to come / please contribute).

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

i emphatically recommend this book. 