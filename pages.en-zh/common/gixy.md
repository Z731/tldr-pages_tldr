# gixy

## English introduction

> Analyze nginx configuration files.
> More information: <https://github.com/yandex/gixy>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Analyze nginx configuration (default path: `/etc/nginx/nginx.conf`):

`gixy`

- EN (no matching Chinese example): Analyze nginx configuration but skip specific tests:

`gixy --skips {{http_splitting}}`

- EN (no matching Chinese example): Analyze nginx configuration with the specific severity level:

`gixy {{-l|-ll|-lll}}`

- EN (no matching Chinese example): Analyze nginx configuration files on the specific path:

`gixy {{path/to/configuration_file_1}} {{path/to/configuration_file_2}}`
