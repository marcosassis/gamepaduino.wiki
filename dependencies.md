# `gamepad` library dependencies

## for `multiplayer` module/functionality

`multiplayer` is turn on by default

to **opt-out** (turn off, don't compile neither include) `multiplayer` functionality you have to define `_GAMEPAD_N64_SINGLEPLAYER` as exampled in `*_gamepad_usb_single.h` files

it depends only on this external module:

* LinkedList: you can install via arduino's libraries manager. see details below.

### LinkedList

for `multiplayer` functionality trough `gamepad` library, you have to [download&install](https://github.com/ivanseidel/LinkedList) and agree to **LinkedList**'s license [terms]((https://github.com/ivanseidel/LinkedList/blob/master/LICENSE.txt)), which is **MIT License**:

> A short and simple permissive license with conditions only requiring preservation of copyright and license notices. Licensed works, modifications, and larger works may be distributed under different terms and without source code.





