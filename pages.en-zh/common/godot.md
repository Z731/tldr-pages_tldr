# godot

## English introduction

> An open source 2D and 3D game engine.
> More information: <https://godotengine.org/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run a project if the current directory contains a `project.godot` file, otherwise open the project manager:

`godot`

- EN (no matching Chinese example): Edit a project (the current directory must contain a `project.godot` file):

`godot -e`

- EN (no matching Chinese example): Open the project manager even if the current directory contains a `project.godot` file:

`godot -p`

- EN (no matching Chinese example): Export a project for a given export preset (the preset must be defined in the project):

`godot --export {{preset}} {{output_path}}`

- EN (no matching Chinese example): Execute a standalone GDScript file (the script must inherit from `SceneTree` or `MainLoop`):

`godot -s {{script.gd}}`
