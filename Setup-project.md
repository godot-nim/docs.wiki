### Directory layout goal:

```diff
  project
+ ├── addons
+ │   └── $projectname
+ │       ├── .gitignore
+ │       ├── config.nims # there are several items that must be set.
+ │       ├── $projectname.gdextension
+ │       ├── $projectname.nimble
+ │       ├── lib
+ │       │   └── $projectname # built shared object
+ │       └── src
+ │           ├── $projectname.nim # entry point of the project
+ │           └── ...
  ├── .gitattributes
  ├── .gitignore
  ├── .godot
  ├── icon.svg
  ├── icon.svg.import
  └── project.godot
```

```diff
  # config.nims
+ --app: lib
+ --noMain: on
+ --define: nimPreviewDotLikeOps
```

```diff
  # $projectname.nimble
+ bin           = @["extension"]
+ binDir        = "lib"


  # Dependencies

  requires "nim >= 2.0.0"

+ requires "gdextcore"
+ requires "gdextgen"
+ requires "gdext"
```