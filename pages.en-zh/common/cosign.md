# cosign

## English introduction

> Container Signing, Verification and Storage in an OCI registry.
> More information: <https://github.com/sigstore/cosign>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Generate a key-pair:

`cosign generate-key-pair`

- EN (no matching Chinese example): Sign a container and store the signature in the registry:

`cosign sign -key {{cosign.key}} {{image}}`

- EN (no matching Chinese example): Sign a container image with a key pair stored in a Kubernetes secret:

`cosign sign -key k8s://{{namespace}}/{{key}} {{image}}`

- EN (no matching Chinese example): Sign a blob with a local key pair file:

`cosign sign-blob --key {{cosign.key}} {{path/to/file}}`

- EN (no matching Chinese example): Verify a container against a public key:

`cosign verify -key {{cosign.pub}} {{image}}`

- EN (no matching Chinese example): Verify images with a public key in a Dockerfile:

`cosign dockerfile verify -key {{cosign.pub}} {{path/to/Dockerfile}}`

- EN (no matching Chinese example): Verify an image with a public key stored in a Kubernetes secret:

`cosign verify -key k8s://{{namespace}}/{{key}} {{image}}`

- EN (no matching Chinese example): Copy a container image and its signatures:

`cosign copy {{example.com/src:latest}} {{example.com/dest:latest}}`
