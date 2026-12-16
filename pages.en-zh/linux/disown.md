# disown

## English introduction

> Allow sub-processes to live beyond the shell that they are attached to.
> See also the `jobs` command.
> More information: <https://www.gnu.org/software/bash/manual/bash.html#index-disown>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Disown the current job:

`disown`

- EN (no matching Chinese example): Disown a specific job:

`disown %{{job_number}}`

- EN (no matching Chinese example): Disown all jobs:

`disown -a`

- EN (no matching Chinese example): Keep job (do not disown it), but mark it so that no future SIGHUP is received on shell exit:

`disown -h %{{job_number}}`
