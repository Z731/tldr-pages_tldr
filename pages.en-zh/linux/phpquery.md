# phpquery

## English introduction

> PHP extension manager for Debian-based OSes.
> More information: <https://helpmanual.io/help/phpquery/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List available PHP versions:

`sudo phpquery -V`

- EN (no matching Chinese example): List available SAPIs for PHP 7.3:

`sudo phpquery -v {{7.3}} -S`

- EN (no matching Chinese example): List enabled extensions for PHP 7.3 with the cli SAPI:

`sudo phpquery -v {{7.3}} -s {{cli}} -M`

- EN (no matching Chinese example): Check if the JSON extension is enabled for PHP 7.3 with the apache2 SAPI:

`sudo phpquery -v {{7.3}} -s {{apache2}} -m {{json}}`
