# rtmpdump

## English introduction

> A tool to dump media content streamed over the RTMP protocol.
> More information: <https://rtmpdump.mplayerhq.hu/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Download a file:

`rtmpdump --rtmp {{rtmp://example.com/path/to/video}} -o {{file.ext}}`

- EN (no matching Chinese example): Download a file from a Flash player:

`rtmpdump --rtmp {{rtmp://example.com/path/to/video}} --swfVfy {{https://example.com/player}} --flashVer "{{LNX 10,0,32,18}}" -o {{file.ext}}`

- EN (no matching Chinese example): Specify connection parameters if they are not detected correctly:

`rtmpdump --rtmp {{rtmp://example.com/path/to/video}} --app {{app_name}} --playpath {{path/to/video}} -o {{file.ext}}`

- EN (no matching Chinese example): Download a file from a server that requires a referrer:

`rtmpdump --rtmp {{rtmp://example.com/path/to/video}} --pageUrl {{https://example.com/webpage}} -o {{file.ext}}`
