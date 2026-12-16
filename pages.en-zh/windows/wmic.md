# wmic

## English introduction

> Interactive shell for detailed information about running processes.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/wmic>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Fundamental grammar:

`wmic {{alias}} {{where_clause}} {{verb_clause}}`

- EN (no matching Chinese example): Show brief details about the currently running processes:

`wmic process list brief`

- EN (no matching Chinese example): Show full details about the currently running processes:

`wmic process list full`

- EN (no matching Chinese example): Access specific fields such as process name, process ID and parent process ID:

`wmic process get {{name,processid,parentprocessid}}`

- EN (no matching Chinese example): Display information about a specific process:

`wmic process where {{name="example.exe"}} list full`

- EN (no matching Chinese example): Display specific fields for a specific process:

`wmic process where processid={{pid}} get {{name,commandline}}`

- EN (no matching Chinese example): Kill a process:

`wmic process {{pid}} delete`
