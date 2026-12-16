# skopeo

## English introduction

> Container image management toolbox.
> Provides various utility commands to manage remote container images.
> More information: <https://github.com/containers/skopeo>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Inspect a remote image from a registry:

`skopeo inspect docker://{{registry_hostname}}/{{image:tag}}`

- EN (no matching Chinese example): List available tags for a remote image:

`skopeo list-tags docker://{{registry_hostname}}/{{image}}`

- EN (no matching Chinese example): Download an image from a registry:

`skopeo copy docker://{{registry_hostname}}/{{image:tag}} dir:{{path/to/directory}}`

- EN (no matching Chinese example): Copy an image from one registry to another:

`skopeo copy docker://{{source_registry}}/{{image:tag}} docker://{{destination_registry}}/{{image:tag}}`

- EN (no matching Chinese example): Delete an image from a registry:

`skopeo delete docker://{{registry_hostname}}/{{image:tag}}`

- EN (no matching Chinese example): Log in to a registry:

`skopeo login --username {{username}} {{registry_hostname}}`
