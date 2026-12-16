# mp4box

## English introduction

> MPEG-4 Systems Toolbox - Muxes streams into MP4 container.
> More information: <https://gpac.wp.imt.fr/mp4box>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display information about an existing MP4 file:

`mp4box -info {{path/to/file}}`

- EN (no matching Chinese example): Add an SRT subtitle file into an MP4 file:

`mp4box -add {{input_subs.srt}}:lang=eng -add {{input.mp4}} {{output.mp4}}`

- EN (no matching Chinese example): Combine audio from one file and video from another:

`mp4box -add {{input1.mp4}}#audio -add {{input2.mp4}}#video {{output.mp4}}`
