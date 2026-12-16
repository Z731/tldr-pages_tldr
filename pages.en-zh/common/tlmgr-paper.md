# tlmgr paper

## English introduction

> Manage paper size options of an TeX Live installation.
> More information: <https://www.tug.org/texlive/tlmgr.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show the default paper size used by all TeX Live programs:

`tlmgr paper`

- EN (no matching Chinese example): Set the default paper size for all TeX Live programs to A4:

`sudo tlmgr paper {{a4}}`

- EN (no matching Chinese example): Show the default paper size used by a specific TeX Live program:

`tlmgr {{pdftex}} paper`

- EN (no matching Chinese example): Set the default paper size for a specific TeX Live program to A4:

`sudo tlmgr {{pdftex}} paper {{a4}}`

- EN (no matching Chinese example): List all available paper sizes for a specific TeX Live program:

`tlmgr {{pdftex}} paper --list`

- EN (no matching Chinese example): Dump the default paper size used by all TeX Live programs in JSON format:

`tlmgr paper --json`
