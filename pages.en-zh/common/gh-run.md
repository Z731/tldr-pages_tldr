# gh run

## English introduction

> View, run and watch recent GitHub Actions workflow runs.
> More information: <https://cli.github.com/manual/gh_run>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Interactively select a run to see information about the jobs:

`gh run view`

- EN (no matching Chinese example): Display information about a specific run:

`gh run view {{workflow_run_number}}`

- EN (no matching Chinese example): Display information about the steps of a job:

`gh run view --job={{job_number}}`

- EN (no matching Chinese example): Display the log of a job:

`gh run view --job={{job_number}} --log`

- EN (no matching Chinese example): Check a specific workflow and exit with a non-zero status if the run failed:

`gh run view {{workflow_run_number}} --exit-status && {{echo "run pending or passed"}}`

- EN (no matching Chinese example): Interactively select an active run and wait until it's done:

`gh run watch`

- EN (no matching Chinese example): Display the jobs for a run and wait until it's done:

`gh run watch {{workflow_run_number}}`

- EN (no matching Chinese example): Re-run a specific workflow:

`gh run rerun {{workflow_run_number}}`
