Make sure the library is installed according to the [Setup library](https://github.com/godot-nim/docs/wiki/Setup-library).

[Here](https://github.com/godot-nim/demo) is a list of demo projects provided by godot-nim.
Once you have extracted the zip to be cloned, cd to the project you are interested in.

All demonstrations can be executed in the following three steps.

### 1. run `nimble build` in `res://addons/extension`

This will create a dynamic library at `res://addons/extension/lib/extension`.

> **( ! ) Required for first time**
>
> ### 2. setup godot's project files
>
> run `godot --editor` at `res://.` to create the project data (**.godot/**).
>
> At this point, an error message stating that initialization of the extension has failed will be output. This is a bug, but not a problem. Reloading or closing the project will resolve it.

### 3. press `F5` while godot editor or run `godot` to play the demo!
