# tests

todo: link and organize (detail more?) test already done


## tests todo

[code todo](https://github.com/marcosassis/gamepaduino/search?q=todo&type=Code&utf8=%E2%9C%93)


## things to test

here, we're first oriented by (physical) things, not by modules of software (see other wiki pages)

```
- test [3x] N64 c. + [2x] SNES c. on same board
- try gamepad id 0 hehe
- 
```

### controllers

#### mine and tested

- `[_x] i have` _(first is number of items)_
  - tests
    - code modules
      - boards


* ##### `[3x] N64 controllers`

  - ###### tested simultaneously: `[2x]`                              : **OK**
    - with `midi_instrument` (over my prototype `midi_usb_interface`) : **OK**
    - with `gamepad_joystick_adapter` (USB HID)                       : **OK**
      - both with my [16MHz] `pro micro` board


* ##### `[2x] SNES controllers`

  - ###### tested simultaneously: `[2x]`                              : **OK**
    - with `midi_instrument` (over my prototype `midi_usb_interface`) : **OK**
    - with `gamepad_joystick_adapter` (USB HID)                       : **OK**
      - both with my [16MHz] `pro micro` board
  - ###### tested simultaneously: [4x]                                : **OK**      
    - > - _with previous versions / prototypes_                       : **OK**
      >   - _now everything is much more optimized,
      >     i'm anxious to buy more controllers and test full load multiplayer_
      >   - _(possible: [5x] for MIDIUSB and [4x] for JoystickArduinoLibrary)_


* ##### `heterogeneous controllers tests/setups`

  - ###### with `[2x]` two [16MHz] `pro micro` boards                 : **OK**
  - ###### with `[2x]` SNES controllers on 1 `pro micro` and `[2x]` N64 controllers on another : **OK**
    - with `gamepad_joystick_adapter` (USB HID)                       : **OK**
    - in this test i could play multiplayer on ZSNES using N64 gamepads with almost as same mapping than SNES ones.
      (you can see respective files for details on `::bid` 's of these interfaces.)
      opposite is also same (on P64), except that it makes _no sense_
      (since N64 games are designed to expect more kinds of inputs than with SNES).
    - [plugged on same PC]
      - > 
        > - it's important to notice that IDs on `JoystickArduinoLibrary` are the USB HID related IDs,
        >   so you have to define non-conflicting IDs, even on different boards, and that is it
        > - besides this, JoystickArduinoLibrary limits the effectively number of possible
        >   endpoints to 4 (different joysticks showed by the same board)
        > - the number of endpoints `ATmega32u4` allows are 6, one i don't remember, other i think is for
        >   serial port(so if you don't want to program your device externally...)
        > - `gamepad` `HID` classes IDs allowed are 1 to 4
        >   - this turns on USB/HID IDs as `hidReportId=gamepadobj.id+2`


