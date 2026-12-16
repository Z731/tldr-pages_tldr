# ipfs

## English introduction

> Inter Planetary File System.
> A peer-to-peer hypermedia protocol. Aims to make the web more open.
> More information: <https://ipfs.io>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Add a file from local to the filesystem, pin it and print the relative hash:

`ipfs add {{path/to/file}}`

- EN (no matching Chinese example): Add a directory and its files recursively from local to the filesystem and print the relative hash:

`ipfs add -r {{path/to/directory}}`

- EN (no matching Chinese example): Save a remote file and give it a name but not pin it:

`ipfs get {{hash}} -o {{path/to/file}}`

- EN (no matching Chinese example): Pin a remote file locally:

`ipfs pin add {{hash}}`

- EN (no matching Chinese example): Display pinned files:

`ipfs pin ls`

- EN (no matching Chinese example): Unpin a file from the local storage:

`ipfs pin rm {{hash}}`

- EN (no matching Chinese example): Remove unpinned files from local storage:

`ipfs repo gc`
