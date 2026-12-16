# fswebcam

## English introduction

> Small and simple webcam for *nix.
> More information: <https://www.sanslogic.co.uk/fswebcam>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Take a picture:

`fswebcam {{filename}}`

- EN (no matching Chinese example): Take a picture with custom resolution:

`fswebcam -r {{width}}x{{height}} {{filename}}`

- EN (no matching Chinese example): Take a picture from selected device(Default is `/dev/video0`):

`fswebcam -d {{device}} {{filename}}`

- EN (no matching Chinese example): Take a picture with timestamp(timestamp string is formatted by strftime):

`fswebcam --timestamp {{timestamp}} {{filename}}`
