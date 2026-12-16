# fly

## English introduction

> Command-line tool for concourse-ci.
> More information: <https://concourse-ci.org/fly.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Authenticate with and save concourse target:

`fly --target {{target_name}} login --team-name {{team_name}} -c {{https://ci.example.com}}`

- EN (no matching Chinese example): List targets:

`fly targets`

- EN (no matching Chinese example): List pipelines:

`fly -t {{target_name}} pipelines`

- EN (no matching Chinese example): Upload or update a pipeline:

`fly -t {{target_name}} set-pipeline --config {{pipeline.yml}} --pipeline {{pipeline_name}}`

- EN (no matching Chinese example): Unpause pipeline:

`fly -t {{target_name}} unpause-pipeline --pipeline {{pipeline_name}}`

- EN (no matching Chinese example): Show pipeline configuration:

`fly -t {{target_name}} get-pipeline --pipeline {{pipeline_name}}`

- EN (no matching Chinese example): Update local copy of fly:

`fly -t {{target_name}} sync`

- EN (no matching Chinese example): Destroy pipeline:

`fly -t {{target_name}} destroy-pipeline --pipeline {{pipeline_name}}`
