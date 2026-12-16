# ed

## English introduction

> The original Unix text editor.
> See also: `awk`, `sed`.
> More information: <https://www.gnu.org/software/ed/manual/ed_manual.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start an interactive editor session with an empty document:

`ed`

- EN (no matching Chinese example): Start an interactive editor session with an empty document and a specific [p]rompt:

`ed -p '> '`

- EN (no matching Chinese example): Start an interactive editor session with an empty document and without diagnostics, byte counts and '!' prompt:

`ed -s`

- EN (no matching Chinese example): Edit a specific file (this shows the byte count of the loaded file):

`ed {{path/to/file}}`

- EN (no matching Chinese example): Replace a string with a specific replacement for all lines:

`,s/{{regular_expression}}/{{replacement}}/g`
