# prctl

## English introduction

> Get or set the resource controls of running processes, tasks, and projects.
> More information: <https://www.unix.com/man-page/sunos/1/prctl>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Examine process limits and permissions:

`prctl {{pid}}`

- EN (no matching Chinese example): Examine process limits and permissions in machine parsable format:

`prctl -P {{pid}}`

- EN (no matching Chinese example): Get specific limit for a running process:

`prctl -n process.max-file-descriptor {{pid}}`
