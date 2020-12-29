## Create a valid capsicain.ini config file

Create a new file that replaces the default capsicain.ini

Put a single line in there:

`[layer_1]`

Check that capsicain starts up. It doesn't do anything since the config is empty.


## How to remap the A key to F

Below [layer_1], add

`REWIRE A F`

Reload the config with [ESC]+[R] (or close and start capsicain)

Now, if you press the [A] key, you get an F.

This is a hard, unconditional rule. This happens always and in every app / game / virtual machine.

This happens regardless of any other key that may be pressed.


## How to find the labels for my keys

The key labels that you put into the .ini are different from Autohotkey.

The labels for "simple" keys are the same as what is printed on your keycaps

`A B C ... Y Z  1 2 3 ... 9 0 , . `

These labels are obvious only on US-English keyboards:  
`/ ; ' \ [ ] - = `

If you use an international keyboard layout, this is a bit confusing.  
For example, Windows translates the [;] key to "Ö" on a German keyboard - but it is still the [;] key!

**To see the label for a key**

1. Press [ESC]+[D] (Debug mode, capsicain console shows every key event)
2. Tap [A]
3. The console shows `( 123 ms) [       `**A**`v =1e 0] [M:0]       (0 ms) -- {Av #1}.`
4. -> key label is "A"
5. Press any key you want and you see its label

**! Be Careful** if you select something in the console, this will freeze the console, and all keyboard input.  
Make sure you right-click into the console after copying.


**Common key labels**

 `SPACE RET BSP INS DEL TAB CAPS LSHF LCTRL LWIN LALT RSHF RCTRL RWIN RALT F1..F12 

For example, `REWIRE BSP RSHF` will turn your backspace key into a right Shift key.


**Nothing happens for some keys?**

Not all keys send out a key code. In that case, you cannot do anything with it.

For example, [Fn] is often handled by the keyboard.

Logitech media buttons like "Volume+" send 'special' USB codes, not key events.


## How to stop capsicain

Ways to get your normal keyboard back:
- close the capsicain window
- press [ESC]+[X] to close (useful if you are in a game and don't see the desktop)
- press [ESC]+[0] for layer 0. Press [ESC]+[1] to activate your config again.

