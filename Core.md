## Description
The core of Pile. Contains the main loop and takes care of Core Modules.

## Getters
Core references all Core Modules, `Core.System`, `Core.Graphics` and `Core.Audio`.
`Core.Input` and `Core.Window` are also directly accessable. These are both driven by the System module.

`Core.Title` is the name of the application, not necessarily the window title. While it is also used as the default window name, it should'nt be used as the primary way to set it (See Window). Title is also used to create `System.UserPath` (for example ./AppData/Roaming/ExampleGame/), thus should not change and be the actual application name.

## Functions
`Core.Initialize(...)` has to be called once before first anything depending on `Core`, typically in the main function. It assignes and initalizes Core Modules (includes creating Input instance and creating/opening a window) among other things.

`Core.Start(...)` starts running a `Game` instance. This contains the core loop.

`Core.Exit()` tells Core to stop running the `Game` instance the next time a loop is completed. This normally closes the application.