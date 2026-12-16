# bw

## English introduction

> A CLI to access and manage a Bitwarden vault.
> More information: <https://help.bitwarden.com/article/cli/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Log in to a Bitwarden user account:

`bw login`

- EN (no matching Chinese example): Log out of a Bitwarden user account:

`bw logout`

- EN (no matching Chinese example): Search and display items from Bitwarden vault:

`bw list items --search {{github}}`

- EN (no matching Chinese example): Display a particular item from Bitwarden vault:

`bw get item {{github}}`

- EN (no matching Chinese example): Create a folder in Bitwarden vault:

`{{echo -n '{"name":"My Folder1"}' | base64}} | bw create folder`
