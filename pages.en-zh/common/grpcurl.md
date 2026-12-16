# grpcurl

## English introduction

> Like cURL, but for gRPC: CLI tool for interacting with gRPC servers.
> More information: <https://github.com/fullstorydev/grpcurl>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Send an empty request:

`grpcurl {{grpc.server.com:443}} {{my.custom.server.Service/Method}}`

- EN (no matching Chinese example): Send a request with a header and a body:

`grpcurl -H "{{Authorization: Bearer $token}}" -d {{'{"foo": "bar"}'}} {{grpc.server.com:443}} {{my.custom.server.Service/Method}}`

- EN (no matching Chinese example): List all services exposed by a server:

`grpcurl {{grpc.server.com:443}} list`

- EN (no matching Chinese example): List all methods in a particular service:

`grpcurl {{grpc.server.com:443}} list {{my.custom.server.Service}}`
