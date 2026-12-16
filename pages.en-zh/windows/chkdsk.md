# chkdsk

## English introduction

> Check file system and volume metadata for errors.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/chkdsk>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Specify the drive letter (followed by a colon), mount point, or volume name to check:

`chkdsk {{volume}}`

- EN (no matching Chinese example): Fix errors on a specific volume:

`chkdsk {{volume}} /f`

- EN (no matching Chinese example): Dismount a specific volume before checking:

`chkdsk {{volume}} /x`

- EN (no matching Chinese example): Change the log file size to the specified size (only for NTFS):

`chkdsk /l{{size}}`
