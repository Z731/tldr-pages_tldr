# pw-record

## English introduction

> Shorthand tool for pw-cat --playback.
> More information: <https://fedoraproject.org/wiki/QA:Testcase_PipeWire_PipeWire_CLI>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all available record targets:

`pw-record --list-targets`

- EN (no matching Chinese example): Record a sample recording using the default target:

`pw-record {{path/to/file.wav}}`

- EN (no matching Chinese example): Record a sample recording at a different volume level:

`pw-record --volume={{0.1}} {{path/to/file.wav}}`

- EN (no matching Chinese example): Record a sample recording using a different sample rate:

`pw-record --rate={{6000}} {{path/to/file.wav}}`
