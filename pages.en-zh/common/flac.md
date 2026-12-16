# flac

## English introduction

> Encodes, decodes and tests FLAC files.
> More information: <https://xiph.org/flac>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Encode a WAV file to FLAC (this will create a FLAC file in the same location as the WAV file):

`flac {{path/to/file.wav}}`

- EN (no matching Chinese example): Encode a WAV file to FLAC, specifying the output file:

`flac -o {{path/to/output.flac}} {{path/to/file.wav}}`

- EN (no matching Chinese example): Decode a FLAC file to WAV, specifying the output file:

`flac -d -o {{path/to/output.wav}} {{path/to/file.flac}}`

- EN (no matching Chinese example): Test a FLAC file for the correct encoding:

`flac -t {{path/to/file.flac}}`
