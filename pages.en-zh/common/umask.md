# umask

## English introduction

> Manage the read/write/execute permissions that are masked out (i.e. restricted) for newly created files by the user.
> More information: <https://manned.org/umask>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display the current mask in octal notation:

`umask`

- EN (no matching Chinese example): Display the current mask in symbolic (human-readable) mode:

`umask -S`

- EN (no matching Chinese example): Change the mask symbolically to allow read permission for all users (the rest of the mask bits are unchanged):

`umask {{a+r}}`

- EN (no matching Chinese example): Set the mask (using octal) to restrict no permissions for the file's owner, and restrict all permissions for everyone else:

`umask {{077}}`
