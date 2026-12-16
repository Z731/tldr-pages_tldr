# sudo

## English introduction

> Executes a single command as the superuser or another user.
> More information: <https://www.sudo.ws/sudo.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run a command as the superuser:

`sudo {{less /var/log/syslog}}`

- EN (no matching Chinese example): Edit a file as the superuser with your default editor:

`sudo --edit {{/etc/fstab}}`

- EN (no matching Chinese example): Run a command as another user and/or group:

`sudo --user={{user}} --group={{group}} {{id -a}}`

- EN (no matching Chinese example): Repeat the last command prefixed with `sudo` (only in `bash`, `zsh`, etc.):

`sudo !!`

- EN (no matching Chinese example): Launch the default shell with superuser privileges and run login-specific files (`.profile`, `.bash_profile`, etc.):

`sudo --login`

- EN (no matching Chinese example): Launch the default shell with superuser privileges without changing the environment:

`sudo --shell`

- EN (no matching Chinese example): Launch the default shell as the specified user, loading the user's environment and reading login-specific files (`.profile`, `.bash_profile`, etc.):

`sudo --login --user={{user}}`

- EN (no matching Chinese example): List the allowed (and forbidden) commands for the invoking user:

`sudo --list`
