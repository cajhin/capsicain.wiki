# Macros

Capsicain provides a simple macro function.

The relevant commands are [ESC] + [ J K L ; ] 

I use it like this:

1. Optional: Show the capsicain console (I like to see it)
1. Open a text editor
1. Press ESC+J (recording of all key events starts)
1. Type whatever you want in the Text editor.  
   Note that all corrections are recorded, too.
1. Press ESC+K (recording stops).  
   Recording automatically stops after 100 characters (looks like you forgot to stop recording)
1. Press ESC+L (the recorded keys are played back).  
   Note that this is *not* a 'paste' but many single key downs and ups.  
   For long texts, this may be too much too fast, and the result is garbled.  
   Solution: press [ESC]+[.] to increase the playback delay between keys from 0 to 1 (usually enough)
1. If you want to reuse that macro in a script:
   Press [ESC]+[;] to copy the macro to the clipboard  
   Press Ctrl+V to paste the clipboard into your text editor  
   That string can be used in a [[Function: sequence()]]


