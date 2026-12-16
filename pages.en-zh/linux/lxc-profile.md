# lxc profile

## English introduction

> Manage profiles for LXD containers.
> More information: <https://linuxcontainers.org/lxd/docs/master/profiles>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all available profiles:

`lxc profile list`

- EN (no matching Chinese example): Show the configuration of a specific profile:

`lxc profile show {{profile_name}}`

- EN (no matching Chinese example): Edit a specific profile in the default editor:

`lxc profile edit {{profile_name}}`

- EN (no matching Chinese example): Edit a specific profile importing the configuration values from a file:

`lxc profile edit {{profile_name}} < {{config.yaml}}`

- EN (no matching Chinese example): Launch a new container with specific profiles:

`lxc launch {{container_image}} {{container_name}} --profile {{profile1}} --profile {{profile2}}`

- EN (no matching Chinese example): Change the profiles of a running container:

`lxc profile assign {{container_name}} {{profile1,profile2}}`
