# git credential

## English introduction

> Retrieve and store user credentials.
> More information: <https://git-scm.com/docs/git-credential>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display credential information, retrieving the username and password from configuration files:

`echo "{{url=https://example.com}}" | git credential fill`

- EN (no matching Chinese example): Send credential information to all configured credential helpers to store for later use:

`echo "{{url=https://example.com}}" | git credential approve`

- EN (no matching Chinese example): Erase the specified credential information from all the configured credential helpers:

`echo "{{url=https://example.com}}" | git credential reject`
