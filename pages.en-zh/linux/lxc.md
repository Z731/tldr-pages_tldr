# lxc

## English introduction

> Manage Linux containers using the lxd REST API.
> Any container names or patterns can be prefixed with the name of a remote server.
> More information: <https://manned.org/lxc>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List local containers matching a string. Omit the string to list all local containers:

`lxc list {{match_string}}`

- EN (no matching Chinese example): List images matching a string. Omit the string to list all images:

`lxc image list [{{remote}}:]{{match_string}}`

- EN (no matching Chinese example): Create a new container from an image:

`lxc init [{{remote}}:]{{image}} {{container}}`

- EN (no matching Chinese example): Start a container:

`lxc start [{{remote}}:]{{container}}`

- EN (no matching Chinese example): Stop a container:

`lxc stop [{{remote}}:]{{container}}`

- EN (no matching Chinese example): Show detailed info about a container:

`lxc info [{{remote}}:]{{container}}`

- EN (no matching Chinese example): Take a snapshot of a container:

`lxc snapshot [{{remote}}:]{{container}} {{snapshot}}`

- EN (no matching Chinese example): Execute a specific command inside a container:

`lxc exec [{{remote}}:]{{container}} {{command}}`
