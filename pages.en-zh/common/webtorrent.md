# webtorrent

## English introduction

> The command-line interface for WebTorrent.
> Supports magnets, URLs, info hashes and `.torrent` files.
> More information: <https://github.com/webtorrent/webtorrent-cli>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Download a torrent:

`webtorrent download "{{torrent_id}}"`

- EN (no matching Chinese example): Stream a torrent to VLC media player:

`webtorrent download "{{torrent_id}}" --vlc`

- EN (no matching Chinese example): Stream a torrent to a Digital Living Network Alliance (DLNA) device:

`webtorrent download "{{torrent_id}}" --dlna`

- EN (no matching Chinese example): Display a list of files for a specific torrent:

`webtorrent download "{{torrent_id}}" --select`

- EN (no matching Chinese example): Specify a file index from the torrent to download:

`webtorrent download "{{torrent_id}}" --select {{index}}`

- EN (no matching Chinese example): Seed a specific file or directory:

`webtorrent seed {{path/to/file_or_directory}}`

- EN (no matching Chinese example): Create a new torrent file for the specified file path:

`webtorrent create {{path/to/file}}`

- EN (no matching Chinese example): Display information for a magnet URI or `.torrent` file:

`webtorrent info {{path/to/file_or_magnet}}`
