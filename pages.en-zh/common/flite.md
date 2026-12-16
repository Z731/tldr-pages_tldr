# flite

## English introduction

> Speech synthesis engine.
> More information: <https://www.festvox.org/flite/doc/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all available voices:

`flite -lv`

- EN (no matching Chinese example): Convert a text string to speech:

`flite -t "{{string}}"`

- EN (no matching Chinese example): Convert the contents of a file to speech:

`flite -f {{path/to/file.txt}}`

- EN (no matching Chinese example): Specify which voice to use:

`flite -voice {{file://path/to/filename.flitevox|url}}`

- EN (no matching Chinese example): Store output into a wav file:

`flite -voice {{file://path/to/filename.flitevox|url}} -f {{path/to/file.txt}} -o {{output.wav}}`

- EN (no matching Chinese example): Display version:

`flite --version`
