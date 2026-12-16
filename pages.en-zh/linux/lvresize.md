# lvresize

## English introduction

> Change the size of a logical volume.
> See also: `lvm`.
> More information: <https://man7.org/linux/man-pages/man8/lvresize.8.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Change the size of a logical volume to 120 GB:

`lvresize --size {{120G}} {{volume_group}}/{{logical_volume}}`

- EN (no matching Chinese example): Extend the size of a logical volume as well as the underlying filesystem by 120 GB:

`lvresize --size +{{120G}} --resizefs {{volume_group}}/{{logical_volume}}`

- EN (no matching Chinese example): Extend the size of a logical volume to 100% of the free physical volume space:

`lvresize --size {{100}}%FREE {{volume_group}}/{{logical_volume}}`

- EN (no matching Chinese example): Reduce the size of a logical volume as well as the underlying filesystem by 120 GB:

`lvresize --size -{{120G}} --resizefs {{volume_group}}/{{logical_volume}}`
