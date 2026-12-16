# peerflix

## English introduction

> Stream video- or audio-based torrents to a media player.
> More information: <https://github.com/mafintosh/peerflix>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Stream the largest media file in a torrent:

`peerflix "{{torrent_url|magnet_link}}"`

- EN (no matching Chinese example): List all streamable files contained in a torrent (given as a magnet link):

`peerflix "{{magnet:?xt=urn:btih:0123456789abcdef0123456789abcdef01234567}}" --list`

- EN (no matching Chinese example): Stream the largest file in a torrent, given as a torrent URL, to VLC:

`peerflix "{{https://example.net/music.torrent}}" --vlc`

- EN (no matching Chinese example): Stream the largest file in a torrent to MPlayer, with subtitles:

`peerflix "{{torrent_url|magnet_link}}" --mplayer --subtitles {{subtitle-file.srt}}`

- EN (no matching Chinese example): Stream all files from a torrent to Airplay:

`peerflix "{{torrent_url|magnet_link}}" --all --airplay`
