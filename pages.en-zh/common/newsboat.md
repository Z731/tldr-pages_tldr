# newsboat

## English introduction

> An RSS/Atom feed reader for text terminals.
> More information: <https://newsboat.org/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): First import feed URLs from an OPML file:

`newsboat -i {{my-feeds.xml}}`

- EN (no matching Chinese example): Alternatively, add feeds manually:

`echo {{https://example.com/path/to/feed}} >> "${HOME}/.newsboat/urls"`

- EN (no matching Chinese example): Start newsboat and refresh all feeds on startup:

`newsboat -r`

- EN (no matching Chinese example): Execute a space-separated list of commands in non-interactive mode:

`newsboat -x {{reload print-unread ...}}`

- EN (no matching Chinese example): See keyboard shortcuts (the most relevant are visible in the status line):

`?`
