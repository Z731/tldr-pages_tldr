# docker save

## English introduction

> Export one or more docker images to archive.
> More information: <https://docs.docker.com/engine/reference/commandline/save/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Save an image by redirecting `stdout` to a tar archive:

`docker save {{image}}:{{tag}} > {{path/to/file.tar}}`

- EN (no matching Chinese example): Save an image to a tar archive:

`docker save --output {{path/to/file.tar}} {{image}}:{{tag}}`

- EN (no matching Chinese example): Save all tags of the image:

`docker save --output {{path/to/file.tar}} {{image_name}}`

- EN (no matching Chinese example): Cherry-pick particular tags of an image to save:

`docker save --output {{path/to/file.tar}} {{image_name:tag1 image_name:tag2 ...}}`
