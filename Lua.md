#summary
pcsx2-1.4.0-rr v3.0 Lua Scripting Function List.  
See also [Lua manual 5.3](http://www.lua.org/manual/5.3/).

#bit
In lua 5.3 bit operations are officially supported.[http://www.lua.org/manual/5.3/manual.html#3.4.2]

#emu
###emu.frameadvance()
Signals to the emulator to resume emulation. Necessary for any lua script while loop or else the emulator will freeze!

###emu.pause()
Pauses emulator when the current frame has finished emulating.

###emu.unpause()
UnPauses emulator.

###int emu.framecount()
Returns the current frame count.

###~~int emu.lagcount()~~
No support.

###~~boolean emu.lagged()~~
No support.


#~~memory~~
No support.


#joypad

###table joypad.get(int port)
Returns a lua table of the controller all buttons state.  
port : 0 is 1 Player. 1 is 2 Player.

* Return Table  

||key|val|
|---|---|---|
|Normal Key|up,right,left,down,select,start,x,circle,square,triangle,l1,l2,l3,r1,r2,r3| false is UnPushed. true is Pushed. |
|Analog Key|l_updown,l_leftright,r_updown,r_leftright| 0~255 , 0 is max left/up. 127 is neutral. 255 max right/down. |


###joypad.set(int port, table buttons)
Sets the buttons to be pressed next frame.


#savestate

###savestate.saveslot(int slotnum)
Saves the current state to the savestate object.

###savestate.loadslot(int slotnum)
Loads the state of the savestate object as the current state.


#movie

###string movie.mode()
Returns "record" if movie is recording, "playback" if movie is replaying input, or nil if there is no movie.

###int movie.length()
Returns the length of the active movie, or otherwise 0.

###string movie.author() / getauthor
Returns the author info field of the movie file, or nil if there is no movie.

###string movie.cdrom() / getcdrom
Returns the name of the cdrom, or nil if there is no movie.

###string movie.name() / getname
Returns the name of the movie file, or nil if there is no movie.

###int movie.rerecordcount()
Returns the rerecord count of the active movie, or otherwise 0.

###movie.stop() / close
Stops the movie.

#~~gui~~
No support.


#other

###print(string)
Prints the message to the console.


