# singularity

## English introduction

> Manage Singularity containers and images.
> More information: <https://singularity-docs.readthedocs.io/en/latest/#commands>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Download a remote image from Sylabs Cloud:

`singularity pull --name {{image.sif}} {{library://godlovedc/funny/lolcow:latest}}`

- EN (no matching Chinese example): Rebuild a remote image using the latest Singularity image format:

`singularity build {{image.sif}} {{docker://godlovedc/lolcow}}`

- EN (no matching Chinese example): Start a container from an image and get a shell inside it:

`singularity shell {{image.sif}}`

- EN (no matching Chinese example): Start a container from an image and run a command:

`singularity exec {{image.sif}} {{command}}`

- EN (no matching Chinese example): Start a container from an image and execute the internal runscript:

`singularity run {{image.sif}}`

- EN (no matching Chinese example): Build a singularity image from a recipe file:

`sudo singularity build {{image.sif}} {{recipe}}`
