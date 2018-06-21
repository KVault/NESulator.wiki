### On the PPU implementation 
On a hardware level, the CPU & PPU in the NES run simultaneously. This is why a game can be coded to make a write out to a PPU register at a certain time during a frame, and the result of this is that the (on-screen) effect occurs in a specific location on the screen. Thus, the first instinct one has for writing a NES emulator is to execute both the CPU & PPU engines alternately on every (NES) clock cycle. **The results of this will give very 
accurate emulation, BUT- doing this will also be VERY processor intense** 
(this will mostly be due to all the overhead of transferring program control 
to so many hardware emulation routines in such little time (1 CPU clock 
cycle)). **As a result, emulators coded like this turn out to be the slowest 
ones.**

### [Memory Map](http://wiki.nesdev.com/w/index.php/CPU_memory_map) 
And a special mention to [Memory mirroring](http://wiki.nesdev.com/w/index.php/Mirroring#Memory_Mirroring)

### [Union in C](http://devdocs.io/c/language/union)
We should consider using Unions to access a byte/nibble/word or different registers with a single access. [This guy](https://stackoverflow.com/questions/20005349/define-union-that-can-access-bits-nibbles-bytes) asked the same question in our lord and savior [StackOverflow](https://lh4.googleusercontent.com/-ZPeKhSfN0ZY/AAAAAAAAAAI/AAAAAAAAAE0/dRK4mggsNcc/photo.jpg?sz=328)