# User Manual

## Command line options
- "--mute" mutes the hole game
- "--debug" activates logging and enables the debug console

## Input

The key bindings are stored in a file named input.mapping aside the executable. If it is not present it will be created with the default key
bindings. The defaul key bindings are:
- ACCEPT=Enter
- UP=ArrowUp
- LEFT=ArrowLeft
- MENU=Space
- RIGHT=ArrowRight
- DOWN=ArrowDown
- DEBUG_CONSOLE=ReverseTab (Shift+Tab)
- ABORT=Backspace,Escape

## Debug Console

The enable the debug console you have to start the game with command line argument "--debug". After launch hit the key bound to input
`DEBUG_CONSOLE` to open it. Currently only the current game state will be bound to the variable `state`, nothing more available.