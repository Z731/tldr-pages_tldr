# ndctl

## English introduction

> Utility for managing Non-Volatile DIMMs.
> More information: <https://manned.org/ndctl>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create an 'fsdax' mode namespace:

`ndctl create-namespace --mode={{fsdax}}`

- EN (no matching Chinese example): Change the mode of a namespace to 'raw':

`ndctl create-namespace --reconfigure={{namespaceX.Y}} --mode={{raw}}`

- EN (no matching Chinese example): Check a sector mode namespace for consistency, and repair if needed:

`ndctl check-namespace --repair {{namespaceX.Y}}`

- EN (no matching Chinese example): List all namespaces, regions, and buses (including disabled ones):

`ndctl list --namespaces --regions --buses --idle`

- EN (no matching Chinese example): List a specific namespace and include lots of additional information:

`ndctl list -vvv --namespace={{namespaceX.Y}}`

- EN (no matching Chinese example): Run a monitor to watch for SMART health events for NVDIMMs on the 'ACPI.NFIT' bus:

`ndctl monitor --bus={{ACPI.NFIT}}`

- EN (no matching Chinese example): Remove a namespace (when applicable) or reset it to an initial state:

`ndctl destroy-namespace --force {{namespaceX.Y}}`
