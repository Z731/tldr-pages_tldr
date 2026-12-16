# setfacl

## English introduction

> Set file access control lists (ACL).
> More information: <https://manned.org/setfacl>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Modify ACL of a file for user with read and write access:

`setfacl -m u:{{username}}:rw {{file}}`

- EN (no matching Chinese example): Modify default ACL of a file for all users:

`setfacl -d -m u::rw {{file}}`

- EN (no matching Chinese example): Remove ACL of a file for a user:

`setfacl -x u:{{username}} {{file}}`

- EN (no matching Chinese example): Remove all ACL entries of a file:

`setfacl -b {{file}}`
