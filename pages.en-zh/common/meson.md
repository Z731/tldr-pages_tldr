# meson

## English introduction

> SCons-like build system that uses python as a front-end language and Ninja as a building backend.
> More information: <https://mesonbuild.com>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Generate a C project with a given name and version:

`meson init --language={{c}} --name={{myproject}} --version={{0.1}}`

- EN (no matching Chinese example): Configure the `builddir` with default values:

`meson setup {{build_dir}}`

- EN (no matching Chinese example): Build the project:

`meson compile -C {{path/to/build_dir}}`

- EN (no matching Chinese example): Run all tests in the project:

`meson test`

- EN (no matching Chinese example): Show the help:

`meson --help`

- EN (no matching Chinese example): Show version info:

`meson --version`
