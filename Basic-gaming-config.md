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

## Debug mode

Debug output is toggled with ESC+D. It takes about a millisecond to print a line for each key event, so if you're hyper serious about your input lag, turn debugging off.


