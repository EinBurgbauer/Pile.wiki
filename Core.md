## Description
The core of Pile. Contains the main loop and takes care of Core Module initialization.

## Getters
`Core.Title` is the name of the application (set in `Config.gameTitle`), not necessarily the window title. While it is also used as the default window name, it shouldn't be used as the primary way to set it (See Window). Title is also used to create `System.UserPath` (for example `Documents/My Games/ExampleGame/`), thus should not change and be a rather constant application or project name. The window title should be set through `Config.windowTitle` (or `System.Window.SetTitle(...)` afterwards). See [EntryPoint](https://github.com/EinBurgbauer/Pile/wiki/EntryPoint).

## Functions
`Core.Run(...)` is the function run to start Pile. You won't have to interact with it since it will be called by `EntryPoint` automatically to start the game with the parameters set in `EntryPoint.Config`. This call has to happen before using Pile features that depend on Core Module functionality. It initializes Core Modules (includes creating/opening a window) among other things and then starts running the `Game` instance. This contains the core loop.

`Core.Exit()` tells `Core` to stop running the `Game` instance the next time a loop is completed. This closes the application.

`Core.Sleep(uint ms)` tells `Core` to suspend the core loop for that amount of milliseconds. It's basically a way for you to `Sleep()` the main thread at a controlled time after the frame. The game itself will not be aware of the sleep time (`Time.Delta` etc. wont include the sleep time).
