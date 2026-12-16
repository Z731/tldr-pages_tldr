# mocp

## English introduction

> Music on Console (MOC) audio player.
> More information: <https://manned.org/mocp>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Launch the MOC terminal UI:

`mocp`

- EN (no matching Chinese example): Launch the MOC terminal UI in a specific directory:

`mocp {{path/to/directory}}`

- EN (no matching Chinese example): Start the MOC server in the background, without launching the MOC terminal UI:

`mocp --server`

- EN (no matching Chinese example): Add a specific song to the play queue while MOC is in the background:

`mocp --enqueue {{path/to/audio_file}}`

- EN (no matching Chinese example): Add songs recursively to the play queue while MOC is in the background:

`mocp --append {{path/to/directory}}`

- EN (no matching Chinese example): Clear the play queue while MOC is in the background:

`mocp --clear`

- EN (no matching Chinese example): Play or stop the currently queued song while MOC is in the background:

`mocp --{{play|stop}}`

- EN (no matching Chinese example): Stop the MOC server while it's in the background:

`mocp --exit`
