# htpasswd

## English introduction

> Create and manage htpasswd files to protect web server directories using basic authentication.
> More information: <https://httpd.apache.org/docs/current/programs/htpasswd.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create/overwrite htpasswd file:

`htpasswd -c {{path/to/file}} {{username}}`

- EN (no matching Chinese example): Add user to htpasswd file or update existing user:

`htpasswd {{path/to/file}} {{username}}`

- EN (no matching Chinese example): Add user to htpasswd file in batch mode without an interactive password prompt (for script usage):

`htpasswd -b {{path/to/file}} {{username}} {{password}}`

- EN (no matching Chinese example): Delete user from htpasswd file:

`htpasswd -D {{path/to/file}} {{username}}`

- EN (no matching Chinese example): Verify user password:

`htpasswd -v {{path/to/file}} {{username}}`

- EN (no matching Chinese example): Display a string with username (plain text) and password (md5):

`htpasswd -nbm demo_user 'example-password'`
