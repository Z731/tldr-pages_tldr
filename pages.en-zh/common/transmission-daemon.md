# transmission-daemon

## English introduction

> Daemon controlled with `transmission-remote` or its web interface.
> See also: `transmission`.
> More information: <https://manned.org/transmission-daemon>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start a headless `transmission` session:

`transmission-daemon`

- EN (no matching Chinese example): Start and watch a specific directory for new torrents:

`transmission-daemon --watch-dir {{path/to/directory}}`

- EN (no matching Chinese example): Dump daemon settings in JSON format:

`transmission-daemon --dump-settings > {{path/to/file.json}}`

- EN (no matching Chinese example): Start with specific settings for the web interface:

`transmission-daemon --auth --username {{username}} --password {{password}} --port {{9091}} --allowed {{127.0.0.1}}`
