# multipass

## English introduction

> CLI to manage Ubuntu virtual machines using native hypervisors.
> More information: <https://multipass.run/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List the aliases that can be used to launch an instance:

`multipass find`

- EN (no matching Chinese example): Launch a new instance, set its name and use a cloud-init configuration file:

`multipass launch -n {{instance_name}} --cloud-init {{configuration_file}}`

- EN (no matching Chinese example): List all the created instances and some of their properties:

`multipass list`

- EN (no matching Chinese example): Start a specific instance by name:

`multipass start {{instance_name}}`

- EN (no matching Chinese example): Show the properties of an instance:

`multipass info {{instance_name}}`

- EN (no matching Chinese example): Open a shell prompt on a specific instance by name:

`multipass shell {{instance_name}}`

- EN (no matching Chinese example): Delete an instance by name:

`multipass delete {{instance_name}}`

- EN (no matching Chinese example): Mount a directory into a specific instance:

`multipass mount {{path/to/local/directory}} {{instance_name}}:{{path/to/target/directory}}`
