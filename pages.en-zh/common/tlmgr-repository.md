# tlmgr repository

## English introduction

> Manage repositories of a TeX Live installation.
> More information: <https://www.tug.org/texlive/tlmgr.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all configured repositories and their tags (if set):

`tlmgr repository list`

- EN (no matching Chinese example): List all packages available in a specific repository:

`tlmgr repository list {{path|url|tag}}`

- EN (no matching Chinese example): Add a new repository with a specific tag (the tag is not required):

`sudo tlmgr repository add {{path|url}} {{tag}}`

- EN (no matching Chinese example): Remove a specific repository:

`sudo tlmgr repository remove {{path|url|tag}}`

- EN (no matching Chinese example): Set a new list of repositories, overwriting the previous list:

`sudo tlmgr repository set {{path|url|tag}}#{{tag}} {{path|url|tag}}#{{tag}} {{...}}`

- EN (no matching Chinese example): Show the verification status of all configured repositories:

`tlmgr repository status`
