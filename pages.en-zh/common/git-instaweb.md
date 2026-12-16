# git instaweb

## English introduction

> Helper to launch a GitWeb server.
> More information: <https://git-scm.com/docs/git-instaweb>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Launch a GitWeb server for the current Git repository:

`git instaweb --start`

- EN (no matching Chinese example): Listen only on localhost:

`git instaweb --start --local`

- EN (no matching Chinese example): Listen on a specific port:

`git instaweb --start --port {{1234}}`

- EN (no matching Chinese example): Use a specified HTTP daemon:

`git instaweb --start --httpd {{lighttpd|apache2|mongoose|plackup|webrick}}`

- EN (no matching Chinese example): Also auto-launch a web browser:

`git instaweb --start --browser`

- EN (no matching Chinese example): Stop the currently running GitWeb server:

`git instaweb --stop`

- EN (no matching Chinese example): Restart the currently running GitWeb server:

`git instaweb --restart`
