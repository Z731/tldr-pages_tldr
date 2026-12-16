# nextflow

## English introduction

> Tool for running computational pipelines. Mostly used for bioinformatics workflows.
> More information: <https://www.nextflow.io>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run a pipeline, use cached results from previous runs:

`nextflow run {{main.nf}} -resume`

- EN (no matching Chinese example): Run a specific release of a remote workflow from GitHub:

`nextflow run {{user/repo}} -revision {{release_tag}}`

- EN (no matching Chinese example): Run with a given work directory for intermediate files, save execution report:

`nextflow run {{workflow}} -work-dir {{path/to/directory}} -with-report {{report.html}}`

- EN (no matching Chinese example): Show details of previous runs in current directory:

`nextflow log`

- EN (no matching Chinese example): Remove cache and intermediate files for a specific run:

`nextflow clean -force {{run_name}}`

- EN (no matching Chinese example): List all downloaded projects:

`nextflow list`

- EN (no matching Chinese example): Pull the latest version of a remote workflow from Bitbucket:

`nextflow pull {{user/repo}} -hub bitbucket`

- EN (no matching Chinese example): Update Nextflow:

`nextflow self-update`
