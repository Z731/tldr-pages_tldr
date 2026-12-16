# krunvm

## English introduction

> CLI-based utility for creating MicroVMs from OCI images.
> More information: <https://github.com/containers/krunvm>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create MicroVM based on Fedora:

`krunvm create {{docker.io/fedora}} --cpus {{number_of_vcpus}} --mem {{memory_in_megabytes}} --name "{{name}}"`

- EN (no matching Chinese example): Start a specific image:

`krunvm start "{{image_name}}"`

- EN (no matching Chinese example): List images:

`krunvm list`

- EN (no matching Chinese example): Change a specific image:

`krunvm changevm --cpus {{number_of_vcpus}} --mem {{memory_in_megabytes}} --name "{{new_vm_name}}" "{{current_vm_name}}"`

- EN (no matching Chinese example): Delete a specific image:

`krunvm delete "{{image_name}}"`
