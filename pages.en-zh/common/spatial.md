# spatial

## English introduction

> A set of commands for managing and developing SpatialOS projects.
> More information: <https://ims.improbable.io/products/spatialos>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run this when you use a project for the first time:

`spatial worker build`

- EN (no matching Chinese example): Build workers for local deployment on Unity on macOS:

`spatial worker build --target=development --target=Osx`

- EN (no matching Chinese example): Build workers for local deployment on Unreal on Windows:

`spatial worker build --target=local --target=Windows`

- EN (no matching Chinese example): Deploy locally:

`spatial local launch {{launch_config}} --snapshot={{snapshot_file}}`

- EN (no matching Chinese example): Launch a local worker to connect to your local deployment:

`spatial local worker launch {{worker_type}} {{launch_config}}`

- EN (no matching Chinese example): Upload an assembly to use for cloud deployments:

`spatial cloud upload {{assembly_name}}`

- EN (no matching Chinese example): Launch a cloud deployment:

`spatial cloud launch {{assembly_name}} {{launch_config}} {{deployment_name}}`

- EN (no matching Chinese example): Clean worker directories:

`spatial worker clean`
