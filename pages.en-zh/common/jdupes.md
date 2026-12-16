# jdupes

## English introduction

> A powerful duplicate file finder and an enhanced fork of fdupes.
> More information: <https://github.com/jbruchon/jdupes>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Search a single directory:

`jdupes {{path/to/directory}}`

- EN (no matching Chinese example): Search multiple directories:

`jdupes {{directory1}} {{directory2}}`

- EN (no matching Chinese example): Search all directories recursively:

`jdupes --recurse {{path/to/directory}}`

- EN (no matching Chinese example): Search directory recursively and let user choose files to preserve:

`jdupes --delete --recurse {{path/to/directory}}`

- EN (no matching Chinese example): Search multiple directories and follow subdirectores under directory2, not directory1:

`jdupes {{directory1}} --recurse: {{directory2}}`

- EN (no matching Chinese example): Search multiple directories and keep the directory order in result:

`jdupes -O {{directory1}} {{directory2}} {{directory3}}`
