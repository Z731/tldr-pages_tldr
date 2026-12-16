# nano

## English introduction

> Command-line text editor. An enhanced `Pico` clone.
> More information: <https://nano-editor.org>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start the editor:

`nano`

- EN (no matching Chinese example): Start the editor without using configuration files:

`nano --ignorercfiles`

- EN (no matching Chinese example): Open specific files, moving to the next file when closing the previous one:

`nano {{path/to/file1 path/to/file2 ...}}`

- EN (no matching Chinese example): Open a file and position the cursor at a specific line and column:

`nano +{{line}},{{column}} {{path/to/file}}`

- EN (no matching Chinese example): Open a file and enable soft wrapping:

`nano --softwrap {{path/to/file}}`

- EN (no matching Chinese example): Open a file and indent new lines to the previous line's indentation:

`nano --autoindent {{path/to/file}}`

- EN (no matching Chinese example): Open a file and create a backup file (`path/to/file~`) on save:

`nano --backup {{path/to/file}}`
