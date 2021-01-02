I always play with a controller, so I don't have a battle tested gaming config. 

Here's some things you might want to use.

## Move WASD to IJKL, and CapsLock to RightAlt

Pressing I results in W, and so on. RightAlt is now a second CapsLock key.

```
GLOBAL capsicainOnOffKey SCRLOCK 

[layer_1]
REWIRE I W
REWIRE J A
REWIRE K S
REWIRE L D
REWIRE RALT CAPS
```

The special thing about gaming is that you don't need a complete keyboard.  
With this config, you have two 'W' keys and no 'I', but it doesn't matter while you're in the game.

You have to switch back to 'normal keyboard' to type text.  
The `GLOBAL` line lets you turn capsicain on and off with the ScrollLock key. See [[Keyword: GLOBAL]] for details.

You can always press ESC+0 to disable, and ESC+1 to enable.

## Multiple configs

You may want to have a different config for each game.  
If gameA uses "Jump = T" and gameB uses "Jump = Control", then you could choose your own "Jump = Space", and map Space for each game.

Extra config so LCtrl + F11/F12 lets you switch the layers.  
You can always switch to a layer with ESC + 1..9 without specifying anything.  

```
[layer_1]
OPTION layerName Witcher3
REWIRE Space T
COMBO F12  [..&.] > layerSwitch(2)

[layer_2]
OPTION layerName RDR2
REWIRE Space LCtrl
COMBO F11  [..&.] > layerSwitch(1)
```

Note: you could use the plain, unmodified F11/F12 keys to switch, with `COMBO F12  [] > layerSwitch(2)`, but then you no longer have a working F12 key.

## Debug mode

Debug output is toggled with ESC+D. It takes about a millisecond to print a line for each key event, so if you're ultra serious about your input lag, turn debugging off before you enter the World championship finals.


