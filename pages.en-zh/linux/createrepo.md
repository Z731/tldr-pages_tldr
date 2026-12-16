# createrepo

## English introduction

> Initializes an RPM repository in the given directory, including all XML and SQLite files.
> More information: <https://manned.org/createrepo>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Initialize a basic repository in a directory:

`createrepo {{path/to/directory}}`

- EN (no matching Chinese example): Initialize a repository, exclude test RPMs and display verbose logs:

`createrepo -v -x {{test_*.rpm}} {{path/to/directory}}`

- EN (no matching Chinese example): Initialize a repository, using SHA1 as the checksum algorithm, and ignoring symbolic links:

`createrepo -S -s {{sha1}} {{path/to/directory}}`
