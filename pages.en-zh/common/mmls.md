# mmls

## English introduction

> Display the partition layout of a volume system.
> More information: <https://wiki.sleuthkit.org/index.php?title=Mmls>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display the partition table stored in an image file:

`mmls {{path/to/image_file}}`

- EN (no matching Chinese example): Display the partition table with an additional column for the partition size:

`mmls -B -i {{path/to/image_file}}`

- EN (no matching Chinese example): Display the partition table in a split EWF image:

`mmls -i ewf {{image.e01}} {{image.e02}}`

- EN (no matching Chinese example): Display nested partition tables:

`mmls -t {{nested_table_type}} -o {{offset}} {{path/to/image_file}}`
