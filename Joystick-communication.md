# Gamepad control schemes
Format of data to be sent down the i<sup>2</sup>c channel.
Goals here are to keep the amount of data sent to a minimum, so the following descisions have been made.
* Analogue sticks and triggers (axes) have been reduced to 8bit integers down from 16 bit.  127/8 values for direction still seems like it will be enough for the current project.  *Possible revisions could include providing a vector and magnitude as two 8 bit signed integers.*
* All the buttons are bitmasked into two bytes.



## Gamepad Control Scheme 1
console style gamepad, with digital triggers
7 bytes long message

|byte|type|function|
|-|-|-|
1|Joystick type|indicates this control scheme|
2|signed int|left stick x -127 to 128
3|signed int|left stick y  (signed int -127 to 128)
4|signed int|right stick x  (signed int -127 to 128)
5|signed int|right stick y  (-127 to 128)
6|bitmask|d pad (up, right, down left) (first 4 bits) face buttons (last 4 bits)
7|bitmask|shoulder buttons (l1, l2, l3, r1, r2, r3) (first 6 bits) control buttons (start, select) last 2 buttons


## Gamepad Control Scheme 2
console style gamepad, with analogue triggers
9 bytes long message
digital trigger data is also available as in control style 1

|byte|type|function|
|-|-|-|
1|Joystick type|indicates this control scheme|
2|signed int|left stick x -127 to 128
3|signed int|left stick y  (signed int -127 to 128)
4|signed int|right stick x  (signed int -127 to 128)
5|signed int|right stick y  (-127 to 128)
6|bitmask|d pad (up, right, down left) (first 4 bits) face buttons (last 4 bits)
7|bitmask|shoulder buttons (l1, l2, l3, r1, r2, r3) (first 6 bits) control buttons (start, select) last 2 buttons
8|signed int|left trigger
9|signed int|right trigger