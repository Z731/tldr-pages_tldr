# rpcinfo

## English introduction

> Makes an RPC call to an RPC server and reports what it finds.
> More information: <https://manned.org/rpcinfo>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show full table of all RPC services registered on localhost:

`rpcinfo`

- EN (no matching Chinese example): Show concise table of all RPC services registered on localhost:

`rpcinfo -s {{localhost}}`

- EN (no matching Chinese example): Display table of statistics of rpcbind operations on localhost:

`rpcinfo -m`

- EN (no matching Chinese example): Display list of entries of given service name (mountd) and version number (2) on a remote nfs share:

`rpcinfo -l {{remote_nfs_server_ip}} {{mountd}} {{2}}`

- EN (no matching Chinese example): Delete the registration for version 1 of the mountd service for all transports:

`rpcinfo -d {{mountd}} {{1}}`
