# layerSwitch ( layer# )

`layer#` : number between 0 and 9

Makes `layer#` the active layer. 

This is useful if you don't like the default ESC+{number} combos.

## Example

Tapped-LCtrl + F1 -> Layer1 (and F2 -> layer2)
```
COMBO F1  [..T.] > layerSwitch(1)
COMBO F2  [..T.] > layerSwitch(2)
```

## Complications

If your [layer_1] section defines a combo that lets you switch to layer_2,  
then you probably want to define a combo on layer_2 that lets you switch to layer_1.

If you switch to layer 0, by definition combos are not evaluated.   
You can only switch back from layer 0 with ESC+{number}.

If you deal with many layers, you want to put the 'switch' combos into a separate [my_switch_section],
and [[Keyword: INCLUDE]] that section in every layer.

If you mostly work on only two layers, [[Function: layerPrevious()]] is your friend.

