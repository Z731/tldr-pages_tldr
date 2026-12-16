# bosh

## English introduction

> Command-line tool to deploy and manage the bosh director.
> More information: <https://bosh.io/docs/cli-v2/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create local alias for director:

`bosh alias-env {{environment_name}} -e {{ip_address|url}} --ca-cert {{ca_certificate}}`

- EN (no matching Chinese example): List environments:

`bosh environments`

- EN (no matching Chinese example): Log in to the director:

`bosh login -e {{environment}} `

- EN (no matching Chinese example): List deployments:

`bosh -e {{environment}} deployments`

- EN (no matching Chinese example): List environment virtual machines:

`bosh -e {{environment}} vms -d {{deployment}}`

- EN (no matching Chinese example): Ssh into virtual machine:

`bosh -e {{environment}} ssh {{virtual_machine}} -d {{deployment}}`

- EN (no matching Chinese example): Upload stemcell:

`bosh -e {{environment}} upload-stemcell {{stemcell_file|url}}`

- EN (no matching Chinese example): Show current cloud config:

`bosh -e {{environment}} cloud-config`
