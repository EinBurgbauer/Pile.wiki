## Description
Pile's built in application entry point. Provides a main function.
See the [Getting Started](https://github.com/EinBurgbauer/Pile/wiki/Getting-Started) guide for info on how to set your project up to use this.

## Members
The `OnStart` event is called just before `Core` is run. If any call returns `.Err` the application will exit directly. Note that `OnStart` is not called in `Packager` mode since the application will exit before that point.

`Config` are the settings `Core` will be run with. `Config.gameTitle` and `Config.createGame` have to be set during static initialization (or an `OnStart` callback). `Config.windowWidth` and `Config.windowHeight` defaults to 720p. Other options like `windowState` and `windowTitle` can be set optionally.

See [Getting Started](https://github.com/EinBurgbauer/Pile/wiki/Getting-Started), [Template Project](https://github.com/EinBurgbauer/Pile/tree/master/Examples/Template) or [Packager](https://github.com/EinBurgbauer/Pile/wiki/Packager).
