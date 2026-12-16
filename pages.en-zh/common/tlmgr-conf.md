# tlmgr conf

## English introduction

> Manage the TeX Live configuration.
> More information: <https://www.tug.org/texlive/tlmgr.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show the current TeX Live configuration:

`tlmgr conf`

- EN (no matching Chinese example): Show the current `texmf`, `tlmgr`, or `updmap` configuration:

`tlmgr conf {{texmf|tlmgr|updmap}}`

- EN (no matching Chinese example): Show only a specific configuration option:

`tlmgr conf {{texmf|tlmgr|updmap}} {{configuration_key}}`

- EN (no matching Chinese example): Set a specific configuration option:

`tlmgr conf {{texmf|tlmgr|updmap}} {{configuration_key}} {{value}}`

- EN (no matching Chinese example): Delete a specific configuration option:

`tlmgr conf {{texmf|tlmgr|updmap}} --delete {{configuration_key}}`

- EN (no matching Chinese example): Disable the execution of system calls via `\write18`:

`tlmgr conf texmf {{shell_escape}} {{0}}`

- EN (no matching Chinese example): Show all additional `texmf` trees:

`tlmgr conf auxtrees show`
