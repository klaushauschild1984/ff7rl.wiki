# User Manual

## Command line options

- "--mute" mutes the hole game
- "--debug" activates logging and enables the debug console and other debug features
- "--initialState [STATE]" specifies the initial state of the game (only recognized with --debug)

## Input

The key bindings are stored in a file named `input.mapping` aside the executable. If it is not present it will be created with the default key
bindings. The default key bindings are:

- ACCEPT=Enter
- UP=ArrowUp
- LEFT=ArrowLeft
- MENU=Space
- RIGHT=ArrowRight
- DOWN=ArrowDown
- DEBUG_CONSOLE=ReverseTab (Shift+Tab)
- ABORT=Backspace,Escape

## Debug Console

To enable the debug console you have to start the game with command line argument "--debug". After launch hit the key bound to input
`DEBUG_CONSOLE` to open it. The current game state will be bound to the variable `state`. In addition there are the following commands:

- exit() - will exit the game
- describe(Object) - prints detailed information (fields and methods) about the given object