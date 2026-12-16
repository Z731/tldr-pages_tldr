# hashid

## English introduction

> Python3 program that identifies data and password hashes.
> More information: <https://github.com/psypanda/hashID>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Identify hashes from standard input (through typing, copying and pasting, or piping the hash into the program):

`hashid`

- EN (no matching Chinese example): Identify hashes passed as arguments (multiple hashes can be passed):

`hashid {{hash}}`

- EN (no matching Chinese example): Identify hashes on a file (one hash per line):

`hashid {{path/to/hashes.txt}}`

- EN (no matching Chinese example): Show all possible hash types (including salted hashes):

`hashid --extended {{hash}}`

- EN (no matching Chinese example): Show `hashcat`'s mode number and `john`'s format string of the hash types:

`hashid --mode --john {{hash}}`

- EN (no matching Chinese example): Save output to a file instead of printing to standard output:

`hashid --outfile {{path/to/output.txt}} {{hash}}`
