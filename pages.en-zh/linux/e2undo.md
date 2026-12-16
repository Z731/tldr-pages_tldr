# e2undo

## English introduction

> Replay undo logs for an ext2/ext3/ext4 filesystem.
> This can be used to undo a failed operation by an e2fsprogs program.
> More information: <https://man7.org/linux/man-pages/man8/e2undo.8.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display information about a specific undo file:

`e2undo -h {{path/to/undo_file}} {{/dev/sdXN}}`

- EN (no matching Chinese example): Perform a dry-run and display the candidate blocks for replaying:

`e2undo -nv {{path/to/undo_file}} {{/dev/sdXN}}`

- EN (no matching Chinese example): Perform an undo operation:

`e2undo {{path/to/undo_file}} {{/dev/sdXN}}`

- EN (no matching Chinese example): Perform an undo operation and display verbose information:

`e2undo -v {{path/to/undo_file}} {{/dev/sdXN}}`

- EN (no matching Chinese example): Write the old contents of the block to an undo file before overwriting a file system block:

`e2undo -z {{path/to/file.e2undo}} {{path/to/undo_file}} {{/dev/sdXN}}`
