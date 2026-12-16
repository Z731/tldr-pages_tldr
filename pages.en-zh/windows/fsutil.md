# fsutil

## English introduction

> Displays information about file system volumes.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/fsutil>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display a list of volumes:

`fsutil volume list`

- EN (no matching Chinese example): Display information about a volume's file system:

`fsutil fsInfo volumeInfo {{drive_letter|volume_path}}`

- EN (no matching Chinese example): Display the current state of the file system auto-repair for all volumes:

`fsutil repair state`

- EN (no matching Chinese example): Display the dirty bit state of all volumes:

`fsutil dirty query`

- EN (no matching Chinese example): Set the dirty bit state of a volume:

`fsutil dirty set {{drive_letter|volume_path}}`
