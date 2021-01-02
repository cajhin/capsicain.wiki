# Autohotkey

I use Autohotkey for a couple of features that Capsicain cannot do. Generally speaking, Capsicain is a very focused console app and does not understand the Windows GUI. AHK on the other hand is general purpose and can to a thousand things.

To trigger a function in AHK, Capsicain must send a key or key combo, and AHK must have a definition for that.

I use F14 and F15 as special 'modifiers' for AHK messages.

## Example

Caps (=MOD9) + [3] shall copy the selected text to clipboard 3.

```
# capsicain
REWIRE Caps MOD9
COMBO  3   [...& .... ....] > combo(F14+3)  #this sends F14 down, 3 down, 3 up, F14 up
```

```
; AutoHotkey
F14 & 3 up::jCopy2Clipboard(3)
```

Note: F14 and F15 have a hardcoded feature: they are always sent out a bit slow, so that AHK has no problems to keep up.

(there might be a more elegant way to trigger AHK, maybe direct Windows messaging, but I never looked into it. F14 works for me).
