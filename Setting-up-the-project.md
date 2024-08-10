Complete [Your first 2D game - Setting up the project][1] first.

## Setting up Nim workspace

Be sure you are in same directory of project.godot on CLI.

```
gdextwiz new-workspace nim
```

will create [workspace][2]. 

## Making .gdextension file

Here, please copy-paste the following to res://nim/nim.gdextension

```ini
[configuration]

entry_symbol = "init_library"
compatibility_minimum = 4.1

[libraries]

linux = "res://nim/lib/libnim.so"
windows = "res://nim/lib/libnim.dll"
```

See [Godot Engine 4.2 documentation - The .gdextension file][3] for more details.

## Let the project load into the editor

To generate .godot directory, reload the project or run:

```
godot --editor
```

## Testing the project works

Type

```
gdextwiz build
godot
```

and check that the project can be built and executed.


[1]: https://docs.godotengine.org/en/stable/getting_started/first_2d_game/01.project_setup.html
[2]: https://github.com/godot-nim/docs/wiki/Using-gdextwiz#workspace
[3]: https://docs.godotengine.org/en/stable/tutorials/scripting/gdextension/gdextension_file.html