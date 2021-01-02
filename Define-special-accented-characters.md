# Accented characters

There are several ways to do it.

To define many keys with several accents, deadkeys are probably best.  
See [[Function: deadkey()]]

To see how I do it, check the default capsicain.ini and look for the section
[KINGCON_ALT_TAPPED_TO_DEADKEYS]

Note: if you are confused about my choice of deadkeys, for example, I map tapped-Alt + X to deadkey T (~Tilde) - this is because in my config, I press Alt-X to create the ~ character (and so I find it easy to remember that X is also the ~ deadkey that turns n into ñ).

To define a few keys that are used often (like German Umlauts ÄÖÜ), I prefer direct combos.  
This is how I define "MOD12 + ['] = ä"
```
COMBO  ' [&... ...^ ...^] > altChar(132) #ä  without shift
COMBO  ' [&... ...| ...|] > altChar(142) #Ä  with shift
```

Note that you cannot send characters, only key events. [[Function: altChar()]] provides a way to turn special key combos into non-standard characters.
