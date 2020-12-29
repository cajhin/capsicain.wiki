# combo (modifier + keyLabel)

`modifier` : any one real or virtual modifier (LSHF, MOD9, ...)

`keyLabel` : any one real or virtual key (not a modifier, that makes no sense)

Sends a sequence of 
1. modifier down
1. key down
1. key up
1. modifier up

Other modifiers are not touched.  
This can be a problem when combo() is triggered by a real modifier; see [[Function: key()]]

This function is a redundant, simplified version of [[Function: moddedKey()]]

## Example

On MOD9+N, send Ctrl+Left

`COMBO N [...& .... ....] > combo(LCtrl+Left)`