# pio remote

## English introduction

> Helper command for PlatformIO Remote Development.
> `pio remote [command]` takes the same arguments as its locally executing counterpart `pio [command]`.
> More information: <https://docs.platformio.org/en/latest/core/userguide/remote/index.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all active Remote Agents:

`pio remote agent list`

- EN (no matching Chinese example): Start a new Remote Agent with a specific name and share it with friends:

`pio remote agent start --name {{agent_name}} --share {{example1@example.com}} --share {{example2@example.com}}`

- EN (no matching Chinese example): List devices from specified Agents (omit `--agent` to specify all Agents):

`pio remote --agent {{agent_name1}} --agent {{agent_name2}} device list`

- EN (no matching Chinese example): Connect to the serial port of a remote device:

`pio remote --agent {{agent_name}} device monitor`

- EN (no matching Chinese example): Run all targets on a specified Agent:

`pio remote --agent {{agent_name}} run`

- EN (no matching Chinese example): Update installed core packages, development platforms and global libraries on a specific Agent:

`pio remote --agent {{agent_name}} update`

- EN (no matching Chinese example): Run all tests in all environments on a specific Agent:

`pio remote --agent {{agent_name}} test`
