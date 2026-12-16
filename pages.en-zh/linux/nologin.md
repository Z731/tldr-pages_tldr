# nologin

## English introduction

> Alternative shell that prevents a user from logging in.
> More information: <https://manned.org/nologin.5>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Set a user's login shell to `nologin` to prevent the user from logging in:

`chsh -s {{user}} nologin`

- EN (no matching Chinese example): Customize message for users with the login shell of `nologin`:

`echo "{{declined_login_message}}" > /etc/nologin.txt`
