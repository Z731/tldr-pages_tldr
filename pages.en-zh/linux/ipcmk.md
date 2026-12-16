# ipcmk

## English introduction

> Create IPC (Inter-process Communication) resources.
> More information: <https://manned.org/ipcmk>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a shared memory segment:

`ipcmk --shmem {{segment_size_in_bytes}}`

- EN (no matching Chinese example): Create a semaphore:

`ipcmk --semaphore {{element_size}}`

- EN (no matching Chinese example): Create a message queue:

`ipcmk --queue`

- EN (no matching Chinese example): Create a shared memory segment with specific permissions (default is 0644):

`ipcmk --shmem {{segment_size_in_bytes}} {{octal_permissions}}`
