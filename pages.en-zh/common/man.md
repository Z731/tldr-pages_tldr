# man

## English introduction

> Format and display manual pages.
> More information: <https://www.man7.org/linux/man-pages/man1/man.1.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display the man page for a command:

`man {{command}}`

- EN (no matching Chinese example): Display the man page for a command from section 7:

`man {{7}} {{command}}`

- EN (no matching Chinese example): List all available sections for a command:

`man -f {{command}}`

- EN (no matching Chinese example): Display the path searched for manpages:

`man --path`

- EN (no matching Chinese example): Display the location of a manpage rather than the manpage itself:

`man -w {{command}}`

- EN (no matching Chinese example): Display the man page using a specific locale:

`man {{command}} --locale={{locale}}`

- EN (no matching Chinese example): Search for manpages containing a search string:

`man -k "{{search_string}}"`
