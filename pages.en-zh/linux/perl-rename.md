# rename

## English introduction

> Rename multiple files.
> NOTE: this page refers to the command from the `perl-rename` Arch Linux package.
> More information: <https://manned.org/rename>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Rename files using a Perl Common Regular Expression (substitute 'foo' with 'bar' wherever found):

`rename {{'s/foo/bar/'}} {{*}}`

- EN (no matching Chinese example): Dry-run - display which renames would occur without performing them:

`rename -n {{'s/foo/bar/'}} {{*}}`

- EN (no matching Chinese example): Force renaming even if the operation would remove existing destination files:

`rename -f {{'s/foo/bar/'}} {{*}}`

- EN (no matching Chinese example): Convert filenames to lower case (use `-f` in case-insensitive filesystems to prevent "already exists" errors):

`rename 'y/A-Z/a-z/' {{*}}`

- EN (no matching Chinese example): Replace whitespace with underscores:

`rename 's/\s+/_/g' {{*}}`
