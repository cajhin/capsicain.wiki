# sequence ( key_sequence )

`key_sequence` string of key events

This is useful to produce more than one character key with a shortcut.

Writing key sequences manually is tedious. It's usually best to record [[Macros]] and copy the result.

## Syntax

Keys are defined with their usual label.

Keys must be separated with _ underscore h_e_l_l_o

key => Key down, key up event 
&key => Key down event  
^key => Key up event

All key downs must be completed with key ups.

Creating uppercase requires explicit Shift action, like &LShf_a_^LShf

Virtual key SLEEP {ms} results in a pause between key events, like f_u_c_SLEEP:500_BSP_BSP_SLEEP:300_i_n_e

