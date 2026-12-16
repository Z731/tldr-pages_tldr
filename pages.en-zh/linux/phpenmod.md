# phpenmod

## English introduction

> Enable PHP extensions on Debian-based OSes.
> More information: <https://salsa.debian.org/php-team/php-defaults>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Enable the JSON extension for every SAPI of every PHP version:

`sudo phpenmod {{json}}`

- EN (no matching Chinese example): Enable the JSON extension for PHP 7.3 with the cli SAPI:

`sudo phpenmod -v {{7.3}} -s {{cli}} {{json}}`
