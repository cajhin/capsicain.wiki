# REWIRE keyword

REWIRE maps keys to other keys or virtual keys.

Use this for hard, unconditional rules. 

Changing modifiers is usually a job for REWIRE.

## Syntax

`REWIRE (from key)  (to virtualKey)  (optional to virtualKey if tapped )  (optional to virtualKey if tapped-and-hold)`

'key' : keylabel of any real key

'virtualKey' : real key, or a capsicain virtual key like 'MOD9'

'virtualKey' = "//" : skips an optional definition.

## Examples

`REWIRE A B`  
A down results in B down  
A up results in B up

`REWIRE CAPS MOD9`  
CapsLock key results in virtual modifier MOD9

`REWIRE TAB MOD11 TAB`  
Press TAB -> MOD11 down

Tap TAB (press and release without any other key in between) -> TAB down, TAB up

`REWIRE LALT MOD12 // LALT`

Press LALT -> MOD12 down

Tap LALT -> // ignored, taps simply result in MOD12 down, MOD12 up

Tap-once-then-hold-down LALT -> LALT

## Complications

**All REWIREs are processed before COMBOs and ALPHAMAPs**

With this config, both Ctrl-A and Ctrl-B will trigger COMBO B:
```
COMBO A [&.] > ...
COMBO B [&.] > ...
REWIRE A B
```
If you want to change character keys, but not the combos with those keys, it is probably a better idea to map with ALHPA maps instead.

**REWIRE does not wait to check for taps**

If you tap a key, it triggers the optional "if tapped" key.

The initial key down has already triggered the "to key".

If you tap A with this config, it will result in "B down, B up, C down, C up" :
```
REWIRE A B C
```

Note that the "to key" is NOT optional, you cannot put // here.  
(you can map to key 'NOP' NoOPeration though, which is processed, but should not have any effect).

Same logic applies with "Tap and Hold". This will always trigger both the "to" key and the "if tapped" key,
unless the "if tapped" key is "//" (then the tap is ignored).

Tapping should therefore only be used with keys that are rewired to virtual modifiers, like CapsLock to MOD9 or LCtrl if tap-hold:
```
REWIRE CAPS MOD9 // LCTRL
```
When a key is rewired to Shift (`REWIRE CAPS LSHF // LCTRL`) , Tappings will forward Shift events to Windows, which can have unintended side effects.

