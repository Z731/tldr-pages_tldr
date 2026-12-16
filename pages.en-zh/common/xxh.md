# xxh

## English introduction

> Bring your shell with all of your customizations through SSH sessions.
> Note: xxh does not install anything into system directories on the target machine; removing `~/.xxh` will clear all traces of xxh on the target machine.
> More information: <https://github.com/xxh/xxh>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Connect to a host and run the current shell:

`xxh "{{host}}"`

- EN (no matching Chinese example): Install the current shell into the target machine without prompting:

`xxh "{{host}}" ++install`

- EN (no matching Chinese example): Run the specified shell on the target machine:

`xxh "{{host}}" ++shell {{xonsh|zsh|fish|bash|osquery}}`

- EN (no matching Chinese example): Use a specific xxh configuration directory on the target machine:

`xxh "{{host}}" ++host-xxh-home {{~/.xxh}}`

- EN (no matching Chinese example): Use the specified configuration file on the host machine:

`xxh "{{host}}" ++xxh-config {{~/.config/xxh/config.xxhc}}`

- EN (no matching Chinese example): Specify a password to use for the SSH connection:

`xxh "{{host}}" ++password "{{password}}"`

- EN (no matching Chinese example): Install an xxh package on the target machine:

`xxh "{{host}}" ++install-xxh-packages {{package}}`

- EN (no matching Chinese example): Set an environment variable for the shell process on the target machine:

`xxh "{{host}}" ++env {{name}}={{value}}`
