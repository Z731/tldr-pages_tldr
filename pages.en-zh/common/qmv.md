# qmv

## English introduction

> Move files and directories using the default text editor to define the filenames.
> More information: <https://www.nongnu.org/renameutils/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Move a single file (open an editor with the source filename on the left and the target filename on the right):

`qmv {{source_file}}`

- EN (no matching Chinese example): Move multiple JPG files:

`qmv {{*.jpg}}`

- EN (no matching Chinese example): Move multiple directories:

`qmv -d {{path/to/directory1}} {{path/to/directory2}} {{path/to/directory3}}`

- EN (no matching Chinese example): Move all files and directories inside a directory:

`qmv --recursive {{path/to/directory}}`

- EN (no matching Chinese example): Move files, but swap the positions of the source and the target filenames in the editor:

`qmv --option swap {{*.jpg}}`

- EN (no matching Chinese example): Rename all files and folders in the current directory, but show only target filenames in the editor (you can think of it as a kind of simple mode):

`qmv --format=do .`
