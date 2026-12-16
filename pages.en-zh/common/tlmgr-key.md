# tlmgr key

## English introduction

> Manage GPG keys used to verify TeX Live databases.
> More information: <https://www.tug.org/texlive/tlmgr.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all keys for TeX Live:

`tlmgr key list`

- EN (no matching Chinese example): Add a key from a specific file:

`sudo tlmgr key add {{path/to/key.gpg}}`

- EN (no matching Chinese example): Add a key from `stdin`:

`cat {{path/to/key.gpg}} | sudo tlmgr key add -`

- EN (no matching Chinese example): Remove a specific key by its ID:

`sudo tlmgr key remove {{key_id}}`
