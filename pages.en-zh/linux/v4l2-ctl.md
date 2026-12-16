# v4l2-ctl

## English introduction

> Control video devices.
> More information: <https://manned.org/v4l2-ctl>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all video devices:

`v4l2-ctl --list-devices`

- EN (no matching Chinese example): List supported video formats and resolutions of default video device `/dev/video0`:

`v4l2-ctl --list-formats-ext`

- EN (no matching Chinese example): List supported video formats and resolutions of a specific video device:

`v4l2-ctl --list-formats-ext --device {{path/to/video_device}}`

- EN (no matching Chinese example): Get all details of a video device:

`v4l2-ctl --all --device {{path/to/video_device}}`

- EN (no matching Chinese example): Capture a JPEG photo with a specific resolution from video device:

`v4l2-ctl --device {{path/to/video_device}} --set-fmt-video=width={{width}},height={{height}},pixelformat=MJPG --stream-mmap --stream-to={{path/to/output.jpg}} --stream-count=1`

- EN (no matching Chinese example): Capture a raw video stream from video device:

`v4l2-ctl --device {{path/to/video_device}} --set-fmt-video=width={{width}},height={{height}},pixelformat={{format}} --stream-mmap --stream-to={{path/to/output}} --stream-count={{number_of_frames_to_capture}}`

- EN (no matching Chinese example): List all video device's controls and their values:

`v4l2-ctl --list-ctrls --device {{/path/to/video_device}}`
