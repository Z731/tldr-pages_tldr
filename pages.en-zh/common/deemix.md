# deemix

## English introduction

> A barebone deezer downloader library built from the ashes of Deezloader Remix.
> It can be used as a standalone CLI app or implemented in a UI using the API.
> More information: <https://deemix.app>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Download a track or playlist:

`deemix {{https://www.deezer.com/us/track/00000000}}`

- EN (no matching Chinese example): Download track / playlist at a specific bitrate:

`deemix --bitrate {{FLAC|MP3}} {{url}}`

- EN (no matching Chinese example): Download to a specific path:

`deemix --bitrate {{bitrate}} --path {{path}} {{url}}`

- EN (no matching Chinese example): Create a portable deemix config in the current directory:

`deemix --portable --bitrate {{bitrate}} --path {{path}} {{url}}`
