# parallel

## English introduction

> Run commands on multiple CPU cores.
> More information: <https://www.gnu.org/software/parallel>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Gzip several files at once, using all cores:

`parallel gzip ::: {{file1}} {{file2}} {{file3}}`

- EN (no matching Chinese example): Read arguments from `stdin`, run 4 jobs at once:

`ls *.txt | parallel -j4 gzip`

- EN (no matching Chinese example): Convert JPG images to PNG using replacement strings:

`parallel convert {} {.}.png ::: *.jpg`

- EN (no matching Chinese example): Parallel xargs, cram as many args as possible onto one command:

`{{args}} | parallel -X {{command}}`

- EN (no matching Chinese example): Break `stdin` into ~1M blocks, feed each block to `stdin` of new command:

`cat {{big_file.txt}} | parallel --pipe --block 1M {{command}}`

- EN (no matching Chinese example): Run on multiple machines via SSH:

`parallel -S {{machine1}},{{machine2}} {{command}} ::: {{arg1}} {{arg2}}`
