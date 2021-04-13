## How to find the key labels for my keys

The key labels that you use in the capsicain.ini are a bit different from Autohotkey or TMK.

On a keyboard with ANSI layout:

![Capsicain key names ANSI](https://gist.github.com/bitoj/83c6749d4ef00a92094cbd08c96b816f/raw/1e0f1186cc7b8ca284016a432d1d1f4fa463516d/capsicain-names-ansi.png)

and with ISO layout:

![Capsicain key names ISO](https://gist.github.com/bitoj/83c6749d4ef00a92094cbd08c96b816f/raw/1e0f1186cc7b8ca284016a432d1d1f4fa463516d/capsicain-names-iso.png)

For example, `REWIRE BSP RSHF` will turn your backspace key into a right Shift key.


**These labels are obvious only on US-English keyboards**

`/ ; ' \ [ ] - = `

If you use an international keyboard layout, this is a bit confusing.  
For example, Windows translates the [;] key to "Ö" for German language settings - but it is still the [;] key!

**Only on ISO (Euro) boards**

`L\` is the 'left backslash key', between Left Shift and Z.

The right backslash is either above (ANSI) or left of (ISO) the Return key, but it's the same key (scancode).

**Only on Korean boards**

"Hanja" = `LANG2`

"Han/Yeong" = `LANG1`

These keys are special. They send no "key down", only a "key up" (or the other way around?).

If you need a special feature for these keys, open a ticket.

## I cannot find the label for my special key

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

Some unusual keys have a label like `0x5A` (0x + the raw scancode). Just use that in your .ini.

## Nothing happens for some keys?

Not all keys send out a key code. In that case, you cannot do anything with it.

When you press the key, and no new line shows up in the debug output, that key is invisible to the keyboard driver.

For example, [Fn] is often handled by the keyboard.

Logitech media buttons like "Volume+" send 'special' USB codes, not key events.
