# bpftool

## English introduction

> Tool for inspection and simple manipulation of eBPF programs and maps.
> Some subcommands such as `bpftool prog` have their own usage documentation.
> More information: <https://manned.org/bpftool>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List information about loaded `eBPF` programs:

`bpftool prog list`

- EN (no matching Chinese example): List `eBPF` program attachments in the kernel networking subsystem:

`bpftool net list`

- EN (no matching Chinese example): List all active links:

`bpftool link list`

- EN (no matching Chinese example): List all `raw_tracepoint`, `tracepoint`, `kprobe` attachments in the system:

`bpftool perf list`

- EN (no matching Chinese example): List `BPF Type Format (BTF)` data:

`bpftool btf list`

- EN (no matching Chinese example): List information about loaded maps:

`bpftool map list`

- EN (no matching Chinese example): Probe a network device "eth0" for supported `eBPF` features:

`bpftool feature probe dev {{eth0}}`

- EN (no matching Chinese example): Run commands in batch mode from a file:

`bpftool batch file {{myfile}}`
