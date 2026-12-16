# jstack

## English introduction

> Java stack trace tool.
> More information: <https://manned.org/jstack>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Print Java stack traces for all threads in a Java process:

`jstack {{java_pid}}`

- EN (no matching Chinese example): Print mixed mode (Java/C++) stack traces for all threads in a Java process:

`jstack -m {{java_pid}}`

- EN (no matching Chinese example): Print stack traces from Java core dump:

`jstack {{/usr/bin/java}} {{file.core}}`
