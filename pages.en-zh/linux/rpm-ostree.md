# rpm-ostree

## English introduction

> A hybrid image/package system.
> Manage ostree deployments, package layers, filesystem overlays, and boot configuration.
> More information: <https://coreos.github.io/rpm-ostree/administrator-handbook/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show rpm-ostree deployments in the order they will appear in the bootloader:

`rpm-ostree status`

- EN (no matching Chinese example): Show packages which are outdated and can be updated:

`rpm-ostree upgrade --preview`

- EN (no matching Chinese example): Prepare a new ostree deployment with upgraded packages and reboot into it:

`rpm-ostree upgrade --reboot`

- EN (no matching Chinese example): Reboot into the previous ostree deployment:

`rpm-ostree rollback --reboot`

- EN (no matching Chinese example): Install a package into a new ostree deployment and reboot into it:

`rpm-ostree install {{package}} --reboot`
