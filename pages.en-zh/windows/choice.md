# choice

## English introduction

> Prompt user to select a choice and return the selected choice index.
> More information: <https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/choice>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Prompt the current user to select a `Y` or `N` choice:

`choice`

- EN (no matching Chinese example): Prompt the current user to select a [c]hoice from a specific set:

`choice /c {{AB}}`

- EN (no matching Chinese example): Prompt the current user to select a choice with a specific [m]essage:

`choice /m "{{message}}"`

- EN (no matching Chinese example): Prompt the current user to select a [c]ase-[s]ensitive [c]hoice from a specific set:

`choice /cs /c {{Ab}}`

- EN (no matching Chinese example): Prompt the current user to select a choice and prefer the [d]efault choice in a specific [t]ime:

`choice /t {{5}} /d {{N}}`

- EN (no matching Chinese example): Display help:

`choice /?`
