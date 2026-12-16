# chntpw

## English introduction

> A utility that can edit windows registry, reset user password, promote users to administrator by modifying the Windows SAM.
> Boot target machine with live cd like Kali Linux and run with elevated privileges.
> More information: <https://pogostick.net/~pnh/ntpasswd>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all users in the SAM file:

`chntpw -l {{path/to/sam_file}}`

- EN (no matching Chinese example): Edit [u]ser interactively:

`chntpw -u {{username}} {{path/to/sam_file}}`

- EN (no matching Chinese example): Use chntpw [i]nteractively:

`chntpw -i {{path/to/sam_file}}`
