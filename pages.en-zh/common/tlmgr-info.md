# tlmgr info

## English introduction

> Show information about TeX Live packages.
> More information: <https://www.tug.org/texlive/tlmgr.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all available TeX Live packages, prefexing installed ones with `i`:

`tlmgr info`

- EN (no matching Chinese example): List all available collections:

`tlmgr info collections`

- EN (no matching Chinese example): List all available schemes:

`tlmgr info scheme`

- EN (no matching Chinese example): Show information about a specific package:

`tlmgr info {{package_name}}`

- EN (no matching Chinese example): List all files contained in a specific package:

`tlmgr info {{package_name}} --list`

- EN (no matching Chinese example): List all installed packages:

`tlmgr info --only-installed`

- EN (no matching Chinese example): Show only specific information about a package:

`tlmgr info {{package_name}} --data "{{name}},{{category}},{{installed}},{{size}},{{depends}},..."`

- EN (no matching Chinese example): Print all available packages as JSON encoded array:

`tlmgr info --json`
