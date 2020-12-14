## Description
Pile's built in application entry point. Provides a main function.
See the [Getting Started](https://github.com/EinBurgbauer/Pile/wiki/Getting-Started) guide for info on how to set your project up to use this.

## Members
The `OnStart` event is called just before GameMain() is called.

The `GameMain` function reference is where you start up Pile with your game instace. It's "your part of the main function". When this returns `.Err` the application will terminate with ExitCode -1. If `GameMain` is null when trying to execute it, it will result in the former as well, so make sure to assign this, probably in the static constructor of your `Game` override class.
See [Getting Started](https://github.com/EinBurgbauer/Pile/wiki/Getting-Started).

## Launch Options
EntryPoint allows you to register functions and their unique argument name. These launch function will be called when the application is started with that argument. A file called `launch.dat` (if existant) can be used to define a string of launch arguments that will be prepended to the list of run arguments.

Launch function arguments always start with a `-`. If the string you provided doesn't start with one, one will be prepended. The launch function must conform to `Result<void> LaunchDelegate(Span<String> args)`. When returning `.Err`, no further lauch arguments are processed and the application will terminate with ExitCode 1.

Launch functions may take in sub arguments. These don't start with a `-` and are passed into the launch function as a `Span<String>`.

For example, some game may be run like this: `game.exe -resolution 30 60 -windowed -devmode`. Keep in mind that the `30` and `60` are both strings and would need to parsed by the launch function registered under the name `-resolution`. The span passed to that launch function as `args` would be `["30", "60"]`.

See [Packager](https://github.com/EinBurgbauer/Pile/wiki/Packager).