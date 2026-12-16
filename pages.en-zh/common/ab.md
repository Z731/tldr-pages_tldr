# ab

## English introduction

> Apache HTTP server benchmarking tool.
> More information: <https://httpd.apache.org/docs/current/programs/ab.html>.

## 中文介绍

> Apache 基准测试工具。
> 更多信息：<https://httpd.apache.org/docs/current/programs/ab.html>.

## Command examples

- EN: Execute 100 HTTP GET requests to a given URL:

`ab -n {{100}} {{url}}`

- 中文：向目标 URL 执行 100 次 HTTP GET 请求：

`ab -n {{100}} {{url}}`

- EN: Execute 100 HTTP GET requests, in concurrent batches of 10, to a URL:

`ab -n {{100}} -c {{10}} {{url}}`

- 中文：使用 10 个并发请求，同时向目标 URL 执行 100 次 HTTP GET 请求：

`ab -n {{100}} -c {{10}} {{url}}`

- EN: Execute 100 HTTP POST requests to a URL, using a JSON payload from a file:

`ab -n {{100}} -T {{application/json}} -p {{path/to/file.json}} {{url}}`

- 中文：使用来自文件的 JSON 负载对 URL 执行 100 个 HTTP POST 请求：

`ab -n {{100}} -T {{application/json}} -p {{path/to/file.json}} {{url}}`

- EN: Use HTTP [K]eep Alive, i.e. perform multiple requests within one HTTP session:

`ab -k {{url}}`

- 中文：使用 HTTP [K]eep Alive，即在一个 HTTP 会话中执行多个请求：

`ab -k {{url}}`

- EN: Set the maximum number of seconds to spend for benchmarking:

`ab -t {{60}} {{url}}`

- 中文：为基准测试设置最大的测试时间（单位：秒）：

`ab -t {{60}} {{url}}`
