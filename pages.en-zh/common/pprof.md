# pprof

## English introduction

> Command-line tool for visualization and analysis of profile data.
> More information: <https://github.com/google/pprof>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Generate a text report from a specific profiling file, on fibbo binary:

`pprof -top {{./fibbo}} {{./fibbo-profile.pb.gz}}`

- EN (no matching Chinese example): Generate a graph and open it on a web browser:

`pprof -svg {{./fibbo}} {{./fibbo-profile.pb.gz}}`

- EN (no matching Chinese example): Run pprof in interactive mode to be able to manually launch `pprof` on a file:

`pprof {{./fibbo}} {{./fibbo-profile.pb.gz}}`

- EN (no matching Chinese example): Run a web server that serves a web interface on top of `pprof`:

`pprof -http={{localhost:8080}} {{./fibbo}} {{./fibbo-profile.pb.gz}}`

- EN (no matching Chinese example): Fetch a profile from an HTTP server and generate a report:

`pprof {{https://localhost:8080/debug/pprof}}`
