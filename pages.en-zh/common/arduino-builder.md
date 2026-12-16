# arduino-builder

## English introduction

> A command-line tool for compiling arduino sketches.
> DEPRECATION WARNING: This tool is being phased out in favor of `arduino`.
> More information: <https://github.com/arduino/arduino-builder>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Compile a sketch:

`arduino-builder -compile {{path/to/sketch.ino}}`

- EN (no matching Chinese example): Specify the debug level (default: 5):

`arduino-builder -debug-level {{1..10}}`

- EN (no matching Chinese example): Specify a custom build directory:

`arduino-builder -build-path {{path/to/build_directory}}`

- EN (no matching Chinese example): Use a build option file, instead of specifying `--hardware`, `--tools`, etc. manually every time:

`arduino-builder -build-options-file {{path/to/build.options.json}}`

- EN (no matching Chinese example): Enable verbose mode:

`arduino-builder -verbose {{true}}`
