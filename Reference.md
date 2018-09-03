Some references to read and to figure out what we're going to use:

### Talks
* [This crazy ass dude ](https://www.youtube.com/watch?v=fWqBmmPQP40). Must watch
* [Simulating a 6502 in JS](https://www.youtube.com/watch?v=7WuRq-Wmw5o)

### Libs
* For the GUI: [GTK+](https://www.gtk.org) cross-platform GUI toolkit
* What about [Nuklear](https://github.com/vurtun/nuklear) thing for the UI? We could write it in Lua! A lot of people use Lua to script out debugging operations on emulators. Might be a good idea at some point
* [Minimalist C Libraries](http://nullprogram.com/blog/2018/06/10). Examples of low footprint libraries.
* [Suckless](https://suckless.org). Old school libraries and tools, with good practices in mind. Good for references.
* [Single-file public-domain/open source libraries with minimal dependencies](https://github.com/nothings/single_file_libs) More minimalist or single file libs with a low footprint. Some of them are for 2D graphics.
* For logging and debug: [Log4C](http://log4c.sourceforge.net/)? Or should we write our own super-simple logging (To file and console) library? 
* Good old [SDL](https://www.libsdl.org/). Even if it's in C++ we can split UI/Input/Audio in this layer and make the emulator go wild in C? 
* For unit testing. [CTest](https://cmake.org/cmake/help/latest/manual/ctest.1.html#synopsis) Really nice idea, given the fact that we're using CMake already. Just select a different configuration and run those tests! [Here's](https://gitlab.kitware.com/cmake/community/wikis/doc/ctest/Testing-With-CTest) another tutorial, I found it easier to understand.

### Documentation and read
* [Nesdev](http://wiki.nesdev.com/w/index.php/Nesdev) has **a lot** of information available. A good place to start is the [CPU page](http://wiki.nesdev.com/w/index.php/CPU)
* A [PDF](http://nesdev.com/NESDoc.pdf) with loads of good info
* Found this txt [Emulator development guide](http://nesdev.com/NES%20emulator%20development%20guide.txt) it has a lot of how-to's and good practices. Probably not something to begin with, but we'll use it to fine tune the emulator
* More from Nesdev [this](http://nesdev.com/NES%20emulator%20development%20guide.txt) is a plain text guide on how to write an emulator. 
* A 'recent' post on Medium, [interesting read](https://medium.com/@fogleman/i-made-an-nes-emulator-here-s-what-i-learned-about-the-original-nintendo-2e078c9b28fe) but not very technical
* [6502 Emulation notes](http://slack.net/%7Eant/nes-emu/6502.html)
* A good [HOW TO](http://fms.komkon.org/EMUL8/HOWTO.html) on how to write emulation programs. Not specific to NES but it does touch topics about C performance and architecture. Might be a good read
* Yet another [Documentation](http://web.textfiles.com/games/nestech.txt) on how to write an NES emulator. 
* [Post](http://yizhang82.me/nes-emu-overview) about best practices and how to tackle the tasks
* [Visual6502](http://www.visual6502.org/) Javascript physical simulation of a 6502. 
* [Same as above](https://github.com/mist64/perfect6502) but a crazy dude wrote it in C
* [6502 Opcodes](http://www.6502.org/tutorials/6502opcodes.html)
* [Games and its mappers](http://tuxnes.sourceforge.net/nesmapper.txt)
* [Addressing modes](http://www.obelisk.me.uk/6502/addressing.html#IDX)
* [Moar about the addressing](http://www.emulator101.com/6502-addressing-modes.html)
* [Another 6502 reference](http://www.obelisk.me.uk/6502/reference.html)
* [Opcodes in 'C mode'](http://www.oxyron.de/html/opcodes02.html)
* [NESTest](http://www.qmtpro.com/~nes/misc/nestest.txt)
* [Invalid OPcodes](http://www.ffd2.com/fridge/docs/6502-NMOS.extra.opcodes)
* [Writing a NES game](http://blog.tozt.net/2014/10/19/writing-an-nes-game-part-4/)


