# smbclient

## English introduction

> FTP-like client to access SMB/CIFS resources on servers.
> More information: <https://manned.org/smbclient>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Connect to a share (user will be prompted for password; `exit` to quit the session):

`smbclient {{//server/share}}`

- EN (no matching Chinese example): Connect with a different username:

`smbclient {{//server/share}} --user {{username}}`

- EN (no matching Chinese example): Connect with a different workgroup:

`smbclient {{//server/share}} --workgroup {{domain}} --user {{username}}`

- EN (no matching Chinese example): Connect with a username and password:

`smbclient {{//server/share}} --user {{username%password}}`

- EN (no matching Chinese example): Download a file from the server:

`smbclient {{//server/share}} --directory {{path/to/directory}} --command "get {{file.txt}}"`

- EN (no matching Chinese example): Upload a file to the server:

`smbclient {{//server/share}} --directory {{path/to/directory}} --command "put {{file.txt}}"`

- EN (no matching Chinese example): List the shares from a server anonymously:

`smbclient --list={{server}} --no-pass`
