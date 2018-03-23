_work in progress_

# references

# C++

**[pt-br]**

algumas [recomendações](https://wiki.labmola.xyz/lib:bibloteca:recomendacoes) de membros do coletivo `mola` para um bom progresso no aprendizado de C++ =]

nota:
> a leitura em inglês vai ser fundamental para a pessoa estudante em nível intermediário: **infelizmente**. para desenvolver no aprendizado em tecnologia, é preciso acessar inúmeras fontes do mundo todo, quase sempre em inglês (por motivos imperialistas óbvios). e outras pessoas de outras línguas-mãe também precisam acessar e trocar esses mesmos conteúdos. _esse é o motivo pelo qual a língua principal desse repositório é a inglesa._ mas pretendo traduzir tudo assim que possível (assim como incorporar muitas das minhas pesquisas e experiências sobre o assunto em forma de tutoriais bilíngues aqui). se isso for o seu impedimento no momento, por favor me avise que eu dou prioridade para a tradução e adaptação dos tópicos de seu interesse. 
> 
> o contato no [chat telegram](https://t.me/joinchat/B4GWUEiFR6LvA_47JwIgQg) pode ser feito em inglês ou português (assim pessoas brasileiras aprendizes em tecnologia, tipicamente, terão acesso ao máximo de conteúdo).

**[en]**

_all [books](https://wiki.labmola.xyz/lib:bibloteca:recomendacoes) recommended via some `mola` collective members are available in english, enjoy_

# N64

## analog stick

* ### N64 Replacement Thumbstick Test
  * http://s9.zetaboards.com/Nintendo_64_Forever/topic/7360571/1/








# MIDI

## tools (SW)

* #### multiplatform
  * [hairless](http://projectgus.github.io/hairless-midiserial/)
    * > 100% Free Software. For Mac OS X, Windows & Linux.
    * https://github.com/projectgus/hairless-midiserial
      * > * Improves FTDI latency on Linux & Windows. This means better MIDI latency when using FTDI-based devices like the Arduino Duemilanove.
        > * Compatible with the Linux program [ttymidi](http://www.varal.org/ttymidi/), and their Ardumidi library (included in the download.)
        > * NB: To convey **Windows** MIDI data from one bit of software to another, you’ll need a Virtual MIDI passthrough driver. We recommend [loopMIDI](http://www.tobias-erichsen.de/software/loopmidi.html), or there is alternatively the older MIDI Yoke (MIDI Yoke is not recomended for Vista or newer.)
        >   * Windows Vista, 7 & 8 special notes: To use Hairless MIDI<->Serial Bridge’s automatic FTDI latency reduction feature, you may need to “Run As Administrator” when you launch the program.
        > * **How do I use the Arduino MIDI Library?**
        >   * The Arduino MIDI Library is a newer MIDI library than Ardumidi, and seems to be the way of the future. To use this library with Hairless Bridge, you can mostly follow their instructions exactly. The only difference is that you need to initialise the Serial port after the MIDI library, like this: 
        * > ```
          > void setup() {
          >   MIDI.begin();
          >   Serial.begin(115200);
          > }
          > ```



* #### windows
  * [up to win7] [MIDI-OX](http://www.midiox.com/)
    * > It is a 32 bit program    
  * [loopMIDI](http://www.tobias-erichsen.de/software/loopmidi.html)
    * > Virtual loopback MIDI cable for Windows XP up to Windows 10, 32 and 64 bit.
    * > This software can be used to create virtual loopback MIDI-ports to interconnect applications on Windows that want to open hardware-MIDI-ports for communication.
    * > This software uses the [virtualMIDI](http://www.tobias-erichsen.de/software/virtualmidi.html) driver to actually create the ports.

  * [LoopBe1](http://nerds.de/en/loopbe1.html)
    * > A Free Virtual MIDI Driver
    * > LoopBe1 is an internal MIDI device for transferring MIDI data between computer programs. Basically LoopBe1 is an "invisible cable" to connect a MIDI outport of an application to any other application´s MIDI inport.
    * > LoopBe1 is a native Windows™ WDM kernel mode driver, so expect the lowest possible latency. Programs do not need to link with special libraries, so LoopBe1 works with every MIDI or DirectMusic™-capable application.

    
* ##### discussion
  * [_Best Virtual MIDI Cable?_](https://www.kvraudio.com/forum/viewtopic.php?t=382249)
  * [idem](http://forum.cakewalk.com/Looking-for-the-best-Virtual-Midi-Cable-for-Windows-10-64bit-m3620414.aspx)
  * [_pt-br, vídeo: instruções para instalar loopmidi e loopbe_](https://www.youtube.com/watch?v=jRJb5xqMU5A)




## MIDI + arduino


### USB MIDI

* #### tutorials
  * [Arduino (Pro) micro as a USB-MIDI device - the MIDIUSB library](https://www.youtube.com/watch?v=32myesnWLuY)
      * _this method (just library) is much preferred than this [~~older~~](http://forum.arduino.cc/index.php?topic=209594.0) (~~custom arduino core~~)._
    * [part 2](https://www.youtube.com/watch?v=hzdVUuHKQAA)
    * ~~[part 3: Change the Name of your Arduino](https://www.youtube.com/watch?v=6cskac0Dzjo)~~
      * _this is better discussed [here](#how-to-change-de-midi-usb-device-name)_

  
### MIDI

* #### tutorials
  * [SEND AND RECEIVE MIDI WITH ARDUINO](http://www.instructables.com/id/Send-and-Receive-MIDI-with-Arduino/)
  * [How to Make a MIDI Controller with an Arduino](https://www.makeuseof.com/tag/make-midi-controller-arduino/)
  * [BUILDING A BASIC MIDI CONTROLLER PART 1 - EASY 3 POT (POTENTIOMETER) ARDUINO UNO EFFECTS MIDI CONTROLLER (SERIAL-USB)](http://www.instructables.com/id/Easy-3-Pot-Potentiometer-Arduino-Uno-Effects-Midi-/)
  * [Arduino NANO Midi Controller](https://www.youtube.com/watch?v=ellhUszaMZs)
    * > This project is for 5-Pin Midi only NOT USB Midi.
  * [Arduino MIDI Controller Project](https://www.youtube.com/watch?v=a8KR-HbPSuo) _great demo_


#### discussion
  * w/ MIDI-OX
    * [??](http://forum.arduino.cc/index.php?topic=153919.0)
      * > Rugged Circuits MIDI shield has an option for a MIDI-enable
  * ##### endless examples of arduino MIDI projects...
    * [_there is no such thing as HID MIDI (MIDI USB is not HID)_](https://sites.google.com/site/bharatbhushankonka/home/diy-midi-over-usb-using-arduino-uno)
    * [_Ableton Live MIDI Controller_](https://create.arduino.cc/projecthub/etiennedesportes/ableton-live-midi-controller-9182b3)
    * [_Building a DIY Launchpad at Home_](https://www.youtube.com/watch?v=CLRH6NCQN74)
    * [An easy-to-build Arduino MIDI-arpeggiator](https://www.reddit.com/r/synthesizers/comments/7o489h/an_easytobuild_arduino_midiarpeggiator/)












# USB

## USB + arduino

* #### [What are VIDs and PIDs?](https://learn.sparkfun.com/tutorials/pro-micro--fio-v3-hookup-guide#faq-vid)
  * [How to obtain an USB VID/PID for your project](https://www.voti.nl/docs/usb-pid.html)
    * [discussion](https://forum.sparkfun.com/viewtopic.php?t=931)

* #### How to change de MIDI-USB device name
  * to change names it's almost the same [thing](https://learn.sparkfun.com/tutorials/pro-micro--fio-v3-hookup-guide#faq-change-pid)
    * mine, e.g., is in directory `C:\Users\marcos\AppData\Local\Arduino15\packages\SparkFun\hardware\avr\1.1.9\boards.txt`
    * see how it looks [here](https://github.com/sparkfun/Arduino_Boards/blob/master/sparkfun/avr/boards.txt)
    * it's best if you copy entire folder to your `documents\arduino\' (or something) and change all settings (be aware that if you change board's PID you have to reinstall the same sparkfun driver for your "new" hardware = and you cannot sell this shit)
      * mine became: `C:\Users\marcos\Documents\Arduino\hardware\gamepaduino\avr\boards.txt`
    * soon a customization will be available on this repo, plus printscreen-tutorial
    * [this] response is **very** helpful to understand the (manual) driver installation process on windows for sparkfun boards
    * `TODO: write mine, general hardware/folder copy-paste process + manual install sparkfun USB COM driver tutorial`
  * see [discussion](https://github.com/arduino-libraries/MIDIUSB/issues/37)
    * [Make a MIDI USB device with the name you want using Arduino and Arduino compatible boards](http://liveelectronics.musinou.net/MIDIdeviceName.php)
      * > If you want to make a MIDI USB device, I would advise you to use a Teensy as it is really well integrated. Teensy still today stay my first choice when I want to make a USB MIDI device. If you want to change your MIDI device name with a Teensy, you have an exemple sketch in the IDE and explanations [here](https://www.pjrc.com/teensy/td_midi.html).
      * > Note that this library is only working with atmega32u4 based boards and ARM boards, so, that would mean... [lists all boards]
      * more [discussion](https://github.com/rkistner/arcore/issues/26#issuecomment-359121650), [and](http://forum.arduino.cc/index.php?topic=209594.0)
      * [adv] [Arduino IDE 1.5 3rd party Hardware specification](https://github.com/arduino/Arduino/wiki/Arduino-IDE-1.5-3rd-party-Hardware-specification)
        * [adv] [Arduino Hardware Cores migration guide from 1.0 to 1.6](https://github.com/arduino/Arduino/wiki/Arduino-Hardware-Cores-migration-guide-from-1.0-to-1.6)



















# videogame culture

## speedrun

### tools

* http://www.speedrunslive.com/tools/
  * [discussion](https://community.eurogamer.net/thread/302096), [and](https://www.reddit.com/r/speedrun/comments/1ksith/new_to_speedruns_how_do_i_use_a_speed_run_timer/)
    * [speedrun timing accuracy?](https://www.reddit.com/r/speedrun/comments/50ccy0/question_about_splits_and_timers/)
    * [about timing issues and random number generator (RNG) manipulation (then more about timing)](https://youtu.be/u0aRVjtjmB4?t=24m7s)

hardware?

software? ([e.g.](http://www.softpedia.com/get/Desktop-Enhancements/Other-Desktop-Enhancements/Mouse-Recorder-Premium.shtml))

### TAS vs ""legit"" issues

* #### World Record Progression: Sonic 2
  * https://youtu.be/MvY8GEOCRdY?t=13m49s
  * [discussion](https://www.reddit.com/r/speedrun/comments/6uwt2k/world_record_progression_sonic_2/)
  * and [original](http://www.soniccenter.org/forum/index.php?topic=5838.0), with nice discussion about genesis emulators, pity that they are willing for more closed source products (??) an for banning people after inventing new rule a posteriori, awful
