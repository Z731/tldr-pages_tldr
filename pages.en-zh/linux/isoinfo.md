# isoinfo

## English introduction

> Utility programs for dumping and verifying ISO disk images.
> More information: <https://manned.org/isoinfo>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all the files included in an ISO image:

`isoinfo -f -i {{path/to/image.iso}}`

- EN (no matching Chinese example): E[x]tract a specific file from an ISO image and send it out `stdout`:

`isoinfo -i {{path/to/image.iso}} -x {{/PATH/TO/FILE/INSIDE/ISO.EXT}}`

- EN (no matching Chinese example): Show header information for an ISO disk image:

`isoinfo -d -i {{path/to/image.iso}}`
