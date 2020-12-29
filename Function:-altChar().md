# altChar ( number )

`number` any integer number

This produces special characters by sending "AltGr + NumPadNumber" code to Windows.

There are two Windows standards for this, with 3-digit codes and with 4-digit codes.

See [[https://sites.psu.edu/symbolcodes/windows/codealt/]]

This will send:
1. RALT down
1. down+up for each digit, virtually typed on the Numpad
1. RALT up

This will _not_ clear any pressed modfiers, so if Ctrl-A triggers the function, then Ctrl is down and will mess with the Alt combo.

## Example

Tapped Control, E sends € :

`COMBO E [..T.] > altChar(0128)`
