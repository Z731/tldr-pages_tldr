# smbget

## English introduction

> `wget`-like utility for downloading files from SMB servers.
> More information: <https://www.samba.org/samba/docs/current/man-html/smbget.1.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Download a file from a server:

`smbget {{smb://server/share/file}}`

- EN (no matching Chinese example): Download a share or directory recursively:

`smbget --recursive {{smb://server/share}}`

- EN (no matching Chinese example): Connect with a username and password:

`smbget {{smb://server/share/file}} --user {{username%password}}`

- EN (no matching Chinese example): Require encrypted transfers:

`smbget {{smb://server/share/file}} --encrypt`
