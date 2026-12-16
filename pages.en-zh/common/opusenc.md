# opusenc

## English introduction

> Convert WAV or FLAC audio to Opus.
> More information: <https://opus-codec.org/docs/opus-tools/opusenc.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Convert WAV to Opus using default options:

`opusenc {{path/to/input.wav}} {{path/to/output}}.opus`

- EN (no matching Chinese example): Convert stereo audio at the highest quality level:

`opusenc --bitrate {{512}} {{path/to/input.wav}} {{path/to/output}}.opus`

- EN (no matching Chinese example): Convert 5.1 surround sound audio at the highest quality level:

`opusenc --bitrate {{1536}} {{path/to/input.flac}} {{path/to/output}}.opus`

- EN (no matching Chinese example): Convert speech audio at the lowest quality level:

`opusenc {{path/to/input.wav}} --downmix-mono --bitrate {{6}} {{path/to/out}}.opus`
