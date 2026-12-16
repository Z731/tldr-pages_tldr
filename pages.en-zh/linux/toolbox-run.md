# toolbox run

## English introduction

> Run a command in an existing `toolbox` container.
> See also: `toolbox enter`.
> More information: <https://manned.org/toolbox-run>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run a command inside a specific `toolbox` container:

`toolbox run --container {{container_name}} {{command}}`

- EN (no matching Chinese example): Run a command inside a `toolbox` container for a specific release of a distribution:

`toolbox run --distro {{distribution}} --release {{release}} {{command}}`

- EN (no matching Chinese example): Run `emacs` inside a `toolbox` container using the default image for Fedora 36:

`toolbox run --distro {{fedora}} --release {{f36}} {{emacs}}`
