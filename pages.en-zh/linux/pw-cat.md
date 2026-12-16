# pw-cat

## English introduction

> Pipewire tool for playing and recording audio files.
> More information: <https://fedoraproject.org/wiki/QA:Testcase_PipeWire_PipeWire_CLI>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all available playback targets:

`pw-cat --playback --list-targets`

- EN (no matching Chinese example): Play a WAV file over the default target:

`pw-cat --playback {{path/to/file.wav}}`

- EN (no matching Chinese example): List all available record targets:

`pw-cat --record --list-targets`

- EN (no matching Chinese example): Record a sample recording at a different volume level:

`pw-cat --record --volume={{0.1}} {{path/to/file.wav}}`

- EN (no matching Chinese example): Record a sample recording using a different sample rate:

`pw-cat --record --rate={{6000}} {{path/to/file.wav}}`
