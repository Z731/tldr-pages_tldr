# lmms

## English introduction

> Free, open source, cross-platform digital audio workstation.
> Render a `.mmp` or `.mmpz` project file, dump a `.mmpz` as XML, or start the GUI.
> More information: <https://lmms.io>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start the GUI:

`lmms`

- EN (no matching Chinese example): Start the GUI and load external config:

`lmms --config {{path/to/config.xml}}`

- EN (no matching Chinese example): Start the GUI and import MIDI or Hydrogen file:

`lmms --import {{path/to/midi/or/hydrogen/file}}`

- EN (no matching Chinese example): Start the GUI with a specified window size:

`lmms --geometry {{x_size}}x{{y_size}}+{{x_offset}}+{{y_offset}}`

- EN (no matching Chinese example): Dump a `.mmpz` file:

`lmms dump {{path/to/mmpz/file.mmpz}}`

- EN (no matching Chinese example): Render a project file:

`lmms render {{path/to/mmpz_or_mmp/file}}`

- EN (no matching Chinese example): Render the individual tracks of a project file:

`lmms rendertracks {{path/to/mmpz_or_mmp/file}} {{path/to/dump/directory}}`

- EN (no matching Chinese example): Render with custom samplerate, format, and as a loop:

`lmms render --samplerate {{88200}} --format {{ogg}} --loop --output {{path/to/output/file.ogg}}`
