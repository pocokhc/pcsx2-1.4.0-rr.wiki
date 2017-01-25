#summary pcsx2-1.4.0-rr v3.0 Lua Scripting Function List:

*Lua version is 5.3*
See also [http://www.lua.org/manual/5.3/](Lua manual 5.3).

*bit*
In lua 5.3 bit operations are officially supported.

=emu=

===emu.frameadvance()===
Signals to the emulator to resume emulation. Necessary for any lua script while loop or else the emulator will freeze!

===emu.pause()===
Pauses emulator when the current frame has finished emulating.

===int emu.framecount()===
Returns the current frame count.

===~~int emu.lagcount()~~===
No support.

===~~boolean emu.lagged()~~===
No support.


=~~memory~~=
No support.


=joypad=

Before the next frame is emulated, one may set keys to be pressed. The buffer is cleared each frame. 

===table joypad.get(int port) / read===
Returns a table of all buttons. Does not read movie input. Key values are 1 for pressed, nil for not pressed. Keys for joypad table: (A, B, select, start, right, left, up, down, R, L). Keys are case-sensitive. When passed 0, the default joypad is read

===joypad.set(int port, table buttons) / write===
Sets the buttons to be pressed next frame.  Cannot clear buttons.


=savestate=

===savestate.saveslot(int slotnum)===
Saves the current state to the savestate object.

===savestate.loadslot(int slotnum)===
Loads the state of the savestate object as the current state.


=movie=

===string movie.mode()===
Returns "record" if movie is recording, "playback" if movie is replaying input, or nil if there is no movie.

===int movie.length()===
Returns the length of the active movie, or otherwise 0.

===string movie.author() / getauthor===
Returns the author info field of the movie file, or nil if there is no movie.

===string movie.name() / getname===
Returns the name of the movie file, or nil if there is no movie.

===int movie.rerecordcount()===
Returns the rerecord count of the active movie, or otherwise 0.

===movie.stop() / close===
Stops the movie. Cannot be used if there is no movie.


=~~gui~~=
No support.


=other=

===print(string)===
Prints the message to the console.


