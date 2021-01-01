## Create a valid capsicain.ini config file

Create a new file that replaces the default capsicain.ini

Put a single line in there:

`[LAYER_1]`

(you can also write [layer_1], case never matters).

Check that capsicain starts up. It doesn't do anything since the config is empty.

## How to fix an Apple keyboard

The main problem with Apple keyboards is that the [Win] and [Alt] keys are reversed.

Simply press [ESC]+[W] (for **W**in key) to flip the keys. Done.

Note that this will only work for keyboards with an Apple vendor code. It works on mine. Open an issue if it doesn't work on yours.

If you have a PC laptop with an attached Apple keyboard, the keys on the laptop will NOT be flipped. 

**Cool. I want this always on**

Put this in your capsicain.ini:

```
[layer_1]
OPTION FlipAltWinOnAppleKeyboards 
```

## How to remap the A key to F (remap any real key)

Below [layer_1], add

```
[layer_1]
REWIRE A F
```

Save, and Reload the config with [ESC]+[R] (or close and start capsicain)

Now, if you press the [A] key, you get an F.

This is a hard, unconditional rule. This happens always and in every app / game / virtual machine.

This happens regardless of any other key that may be pressed.


## How to find the labels for my keys

The key labels that you put into the .ini are different from Autohotkey or TMK.

**Simple keys**

```
A B C D E F G H I J K L M N O P Q R S T U V W X Y Z 
1 2 3 4 5 6 7 8 9 0 
, . 
F1 F2 F3 .... F23
```

**Modifier and Control key labels**

```
LSHF LCTRL LWIN LALT 
RSHF RCTRL RWIN RALT 
SPACE RET BSP TAB CAPS 
UP DOWN LEFT RIGHT
INS DEL HOME END PGUP PGDOWN
(Numpad keys:) NP0 ... NP9 NP* NP/ NP+ NP-
NUMLOCK SCRLOCK PAUSE
```

For example, `REWIRE BSP RSHF` will turn your backspace key into a right Shift key.


**These labels are obvious only on US-English keyboards**

`/ ; ' \ [ ] - = `

If you use an international keyboard layout, this is a bit confusing.  
For example, Windows translates the [;] key to "Ö" on a German keyboard - but it is still the [;] key!

**Only on ISO (Euro) boards**

`L\` is the 'left backslash key', between Left Shift and Z.

**Only on Korean boards**

"Hanja" = `LANG2`

"Han/Yeong" = `LANG1`

These keys are special. They send no "key down", only a "key up" (or the other way around?).

If you need a special feature for these keys, open a ticket.

**I cannot find the label for my special key**

Either:  
press [ESC]+[C] (for scan**C**odes) for a list of all keys

Or:
1. Press [ESC]+[D] (for **D**ebug mode, capsicain console shows every key event)
2. Tap the left Shift key
3. The console shows `( 123 ms)  [ `**LSHF**`v =2a 0]  [M:0]  (0 ms)  --  {LSHFv #1}.`
4. -> key label for the left shift key is "LSHF"
5. Press any key you want and you see its label

**! Be Careful** if you select something in the console, this will freeze the console, and all keyboard input.  
Make sure you right-click into the console after copying.


**Nothing happens for some keys?**

Not all keys send out a key code. In that case, you cannot do anything with it.

For example, [Fn] is often handled by the keyboard.

Logitech media buttons like "Volume+" send 'special' USB codes, not key events.


## How to stop capsicain

Ways to get your normal keyboard back:
- press [ESC]+Backspace if something is stuck (this will do a soft reset of the keyboard state)
- press [ESC]+[0] for layer 0 (capsicain disabled). Press [ESC]+[1] to activate your layer_1 config again.
- close the capsicain window. Now you have 100% your normal keyboard.
- press [ESC]+[X] to e**X**it (useful if you are in a game and don't see the desktop)

**Define an 'ON/OFF' key**

Put this in your .ini: `GLOBAL capsicainOnOffKey SCRLOCK `

Now you can tap the ScrollLock key to turn capsicain on and off.  
The ScrollLock LED lights up when capsicain is off.  
[ESC] commands will _not_ work when capsicain is turned off.

You can use any other key like F12 instead of SCRLOCK (but careful, using the Enter key will obviously cause trouble).

## I forgot the [ESC] command keys

Press [ESC]+[H] (for **H**elp for a list of all capsicain ESC commands

## I have two keyboards. I want to mess only with one of them.

Put this under your [layer_1]

`OPTION ProcessOnlyFirstKeyboard`

If there is more than one keyboard (e.g. laptop with USB keyboard attached),  
Capsicain will process only the board that sends the first key stroke (after startup or layer change).  
Useful to have a "debugging" board with standard behavior, or a guest board at your workplace.

## I want to move capsicain to the traybar

I'm not a fan of the traybar, but here you go...

Press [ESC]+[T] (for **T**ray)

This toggles traybar <> taskbar icon

To make this permanent, put this line ABOVE your [layer_1] :
```
GLOBAL StartInTraybar

[layer_1]
(...your config...)
```

**If you just want to get the console out of your face:**

`GLOBAL StartMinimized`

Note: the GLOBAL settings are always valid for all layers.

## I want two different configurations, for two apps / games

Let's say you want to change CapsLock to "B" for Photoshop, and to "left control" for games.

```
[layer_1]
REWIRE CAPS B

[layer_2]
REWIRE CAPS LCTRL
```

Now you can switch between configurations with:
- [ESC]+[0] - disable all configurations, standard keys
- [ESC]+[1] - in Photoshop
- [ESC]+[2] - in games

**You can configure up to nine independent layers** ( [layer_1] ... [layer_9] )