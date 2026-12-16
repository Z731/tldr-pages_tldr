# docker commit

## English introduction

> Create a new image from a container’s changes.
> More information: <https://docs.docker.com/engine/reference/commandline/commit/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create an image from a specific container:

`docker commit {{container}} {{image}}:{{tag}}`

- EN (no matching Chinese example): Apply a `CMD` Dockerfile instruction to the created image:

`docker commit --change="CMD {{command}}" {{container}} {{image}}:{{tag}}`

- EN (no matching Chinese example): Apply an `ENV` Dockerfile instruction to the created image:

`docker commit --change="ENV {{name}}={{value}}" {{container}} {{image}}:{{tag}}`

- EN (no matching Chinese example): Create an image with a specific author in the metadata:

`docker commit --author="{{author}}" {{container}} {{image}}:{{tag}}`

- EN (no matching Chinese example): Create an image with a specific comment in the metadata:

`docker commit --message="{{comment}}" {{container}} {{image}}:{{tag}}`

- EN (no matching Chinese example): Create an image without pausing the container during commit:

`docker commit --pause={{false}} {{container}} {{image}}:{{tag}}`

- EN (no matching Chinese example): Display help:

`docker commit --help`
