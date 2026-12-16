# sox

## English introduction

> Sound eXchange: play, record and convert audio files.
> Audio formats are identified by the extension.
> More information: <https://sox.sourceforge.net>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Merge two audio files into one:

`sox -m {{input_audiofile1}} {{input_audiofile2}} {{output_audiofile}}`

- EN (no matching Chinese example): Trim an audio file to the specified times:

`sox {{input_audiofile}} {{output_audiofile}} trim {{start}} {{end}}`

- EN (no matching Chinese example): Normalize an audio file (adjust volume to the maximum peak level, without clipping):

`sox --norm {{input_audiofile}} {{output_audiofile}}`

- EN (no matching Chinese example): Reverse and save an audio file:

`sox {{input_audiofile}} {{output_audiofile}} reverse`

- EN (no matching Chinese example): Print statistical data of an audio file:

`sox {{input_audiofile}} -n stat`

- EN (no matching Chinese example): Increase the volume of an audio file by 2x:

`sox -v 2.0 {{input_audiofile}} {{output_audiofile}}`
