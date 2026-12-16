# monodis

## English introduction

> The Mono Common Intermediate Language (CIL) disassembler.
> More information: <https://www.mono-project.com/docs/tools+libraries/tools/monodis/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Disassemble an assembly to textual CIL:

`monodis {{path/to/assembly.exe}}`

- EN (no matching Chinese example): Save the output to a file:

`monodis --output={{path/to/output.il}} {{path/to/assembly.exe}}`

- EN (no matching Chinese example): Show information about an assembly:

`monodis --assembly {{path/to/assembly.dll}}`

- EN (no matching Chinese example): List the references of an assembly:

`monodis --assemblyref {{path/to/assembly.exe}}`

- EN (no matching Chinese example): List all the methods in an assembly:

`monodis --method {{path/to/assembly.exe}}`

- EN (no matching Chinese example): Show a list of resources embedded within an assembly:

`monodis --manifest {{path/to/assembly.dll}}`

- EN (no matching Chinese example): Extract all the embedded resources to the current directory:

`monodis --mresources {{path/to/assembly.dll}}`
