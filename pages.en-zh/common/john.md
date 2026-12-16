# john

## English introduction

> Password cracker.
> More information: <https://www.openwall.com/john/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Crack password hashes:

`john {{path/to/hashes.txt}}`

- EN (no matching Chinese example): Show passwords cracked:

`john --show {{path/to/hashes.txt}}`

- EN (no matching Chinese example): Display users' cracked passwords by user identifier from multiple files:

`john --show --users={{user_ids}} {{path/to/hashes*}} {{path/to/other/hashes*}}`

- EN (no matching Chinese example): Crack password hashes, using a custom wordlist:

`john --wordlist={{path/to/wordlist.txt}} {{path/to/hashes.txt}}`

- EN (no matching Chinese example): List available hash formats:

`john --list=formats`

- EN (no matching Chinese example): Crack password hashes, using a specific hash format:

`john --format={{md5crypt}} {{path/to/hashes.txt}}`

- EN (no matching Chinese example): Crack password hashes, enabling word mangling rules:

`john --rules {{path/to/hashes.txt}}`

- EN (no matching Chinese example): Restore an interrupted cracking session from a state file, e.g. `mycrack.rec`:

`john --restore={{path/to/mycrack.rec}}`
