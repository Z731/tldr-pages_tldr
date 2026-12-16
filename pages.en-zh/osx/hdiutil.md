# hdiutil

## English introduction

> Utility to create and manage disk images.
> More information: <https://ss64.com/osx/hdiutil.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Mount an image:

`hdiutil attach {{path/to/image_file}}`

- EN (no matching Chinese example): Unmount an image:

`hdiutil detach /Volumes/{{volume_name}}`

- EN (no matching Chinese example): List mounted images:

`hdiutil info`

- EN (no matching Chinese example): Create an ISO image from the contents of a directory:

`hdiutil makehybrid -o {{path/to/output_file}} {{path/to/directory}}`
