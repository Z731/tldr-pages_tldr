# lvreduce

## English introduction

> Reduce the size of a logical volume.
> See also: `lvm`.
> More information: <https://man7.org/linux/man-pages/man8/lvreduce.8.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Reduce a volume's size to 120 GB:

`lvreduce --size {{120G}} {{logical_volume}}`

- EN (no matching Chinese example): Reduce a volume's size by 40 GB as well as the underlying filesystem:

`lvreduce --size -{{40G}} -r {{logical_volume}}`
