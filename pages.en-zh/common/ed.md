# ed

## English introduction

> The original Unix text editor.
> See also: `awk`, `sed`.
> More information: <https://www.gnu.org/software/ed/manual/ed_manual.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start an interactive editor session with an empty document:

`ed`

- EN (no matching Chinese example): Start an interactive editor session with an empty document and a specific prompt:

`ed --prompt='> '`

- EN (no matching Chinese example): Start an interactive editor session with user-friendly errors:

`ed --verbose`

- EN (no matching Chinese example): Start an interactive editor session with an empty document and without diagnostics, byte counts and '!' prompt:

`ed --quiet`

- EN (no matching Chinese example): Start an interactive editor session without exit status change when command fails:

`ed --loose-exit-status`

- EN (no matching Chinese example): Edit a specific file (this shows the byte count of the loaded file):

`ed {{path/to/file}}`

- EN (no matching Chinese example): Replace a string with a specific replacement for all lines:

`,s/{{regular_expression}}/{{replacement}}/g`
