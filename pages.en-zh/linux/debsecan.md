# debsecan

## English introduction

> Debian Security Analyzer, a tool to list vulnerabilities on a particular Debian installation.
> More information: <https://gitlab.com/fweimer/debsecan>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List vulnerable installed packages on the current host:

`debsecan`

- EN (no matching Chinese example): List vulnerable installed packages of a specific suite:

`debsecan --suite {{release_code_name}}`

- EN (no matching Chinese example): List only fixed vulnerabilities:

`debsecan --suite {{release_code_name}} --only-fixed`

- EN (no matching Chinese example): List only fixed vulnerabilities of unstable ("sid") and mail to root:

`debsecan --suite {{sid}} --only-fixed --format {{report}} --mailto {{root}} --update-history`

- EN (no matching Chinese example): Upgrade vulnerable installed packages:

`sudo apt upgrade $(debsecan --only-fixed --format {{packages}})`
