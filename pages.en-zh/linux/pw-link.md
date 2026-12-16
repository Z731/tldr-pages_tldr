# pw-link

## English introduction

> Manage links between ports in PipeWire.
> More information: <https://gitlab.freedesktop.org/pipewire/pipewire/-/wikis/Virtual-Devices>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all audio output and input ports:

`pw-link --output --input`

- EN (no matching Chinese example): Create a link between an output and an input port:

`pw-link {{output_port_name}} {{input_port_name}}`

- EN (no matching Chinese example): Disconnect two ports:

`pw-link --disconnect {{output_port_name}} {{input_port_name}}`

- EN (no matching Chinese example): Display help:

`pw-link -h`
