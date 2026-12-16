# mkvmerge

## English introduction

> Merge and extract multimedia streams.
> More information: <https://mkvtoolnix.download/doc/mkvmerge.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display information about a Matroska file:

`mkvmerge --identify {{path/to/file.mkv}}`

- EN (no matching Chinese example): Extract the audio from track 1 of a specific file:

`mkvextract tracks {{path/to/file.mkv}} {{1}}:{{path/to/output.webm}}`

- EN (no matching Chinese example): Extract the subtitle from track 3 of a specific file:

`mkvextract tracks {{path/to/file.mkv}} {{3}}:{{path/to/subs.srt}}`

- EN (no matching Chinese example): Add a subtitle track to a file:

`mkvmerge --output {{path/to/output.mkv}} {{path/to/file.mkv}} {{path/to/subs.srt}}`
