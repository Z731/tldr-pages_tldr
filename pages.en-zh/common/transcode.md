# transcode

## English introduction

> Transcode video and audio codecs, and convert between media formats.
> More information: <https://manned.org/transcode>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create stabilization file to be able to remove camera shakes:

`transcode -J stabilize -i {{input_file}}`

- EN (no matching Chinese example): Remove camera shakes after creating stabilization file, transform video using XviD:

`transcode -J transform -i {{input_file}} -y xvid -o {{output_file}}`

- EN (no matching Chinese example): Resize the video to 640x480 pixels and convert to MPEG4 codec using XviD:

`transcode -Z 640x480 -i {{input_file}} -y xvid -o {{output_file}}`
