# tr

## English introduction

> Translate characters: run replacements based on single characters and character sets.
> More information: <https://www.gnu.org/software/coreutils/tr>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Replace all occurrences of a character in a file, and print the result:

`tr {{find_character}} {{replace_character}} < {{path/to/file}}`

- EN (no matching Chinese example): Replace all occurrences of a character from another command's output:

`echo {{text}} | tr {{find_character}} {{replace_character}}`

- EN (no matching Chinese example): Map each character of the first set to the corresponding character of the second set:

`tr '{{abcd}}' '{{jkmn}}' < {{path/to/file}}`

- EN (no matching Chinese example): Delete all occurrences of the specified set of characters from the input:

`tr -d '{{input_characters}}' < {{path/to/file}}`

- EN (no matching Chinese example): Compress a series of identical characters to a single character:

`tr -s '{{input_characters}}' < {{path/to/file}}`

- EN (no matching Chinese example): Translate the contents of a file to upper-case:

`tr "[:lower:]" "[:upper:]" < {{path/to/file}}`

- EN (no matching Chinese example): Strip out non-printable characters from a file:

`tr -cd "[:print:]" < {{path/to/file}}`
