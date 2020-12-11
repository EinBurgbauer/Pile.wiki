## Project Setup
Pile depends on [JSON_Beef](https://github.com/Jonathan-Racaud/JSON_Beef) and has to be installed or added to the workspace.

To add Pile to your project:
- add the projects you need to your workspace (right click on your project > add from installed../add existing project.. (depending on how you installed Pile)):
  - Pile (the main project), found in ./Pile/
  - one Graphics, Audio and System implementation, found in ./Implementations/(list of all implementation projects)
- add those to your dependencies (right click on your project > Properties.. > General/Dependencies) by ticking the boxes of all related Pile projects

Pile has its own entry point. While you can have your own main function (just ignoring EntryPoint), and start pile like shown in `Run()`, it might be  more convenient to use `Pile.EntryPoint`, especially when you are using `Packages`.
To use it:
- set your projects startup object (right click on your project > Properties... > General/Beef > General/Startup Object) to `Pile.EntryPoint`
- you have to make sure your game class is included at all, since it is never referenced by Pile, with `[AlwaysInclude]`
- use the static constructor to tell Pile what to do on startup (See example below). Make sure to register all your Importers (if any) in there as well.

## Basic Application
First, you need to override `Game<T>`. `T` should be the class itself. This is used for nothing but supplying a reference to the active game instance with the right type.

To run Pile (in `Run()`), simply run it with implementations of all core modules and your game. To do this, add implementation projects, like `Pile_OpenGL`, `Pile_SDL2` and `Pile_SoLoud` to your dependencies and create the instances. See `ExampleGame.Run`.

```cs
using Pile;
using Pile.Implementations;
using System;

namespace ExampleGameProject
{
  [AlwaysInclude]
  public class ExampleGame : Game<ExampleGame>
  {
    static this()
    {
      // Register our function to be called on main
      EntryPoint.GameMain = => Run;
    }

    static Result<void> Run()
    {
      // Start pile with an instance of our game
      Core.Run(
        new SDL_System(),
        new GL_Graphics(),
        new SL_Audio(),
        1280, 720,
        new ExampleGame(),
        "Example Game");

      return .Ok;
    }

    // This class contains some fundamental overridable methods which are called by Core
    protected override void Startup()
    {
      Log.Message(Core.System.DataPath);
    }
  }
}
```

See [Core](https://github.com/EinBurgbauer/Pile/wiki/Core), [Game](https://github.com/EinBurgbauer/Pile/wiki/Game), [EntryPoint](https://github.com/EinBurgbauer/Pile/wiki/EntryPoint)