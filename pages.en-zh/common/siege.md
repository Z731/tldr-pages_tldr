# siege

## English introduction

> HTTP loadtesting and benchmarking tool.
> More information: <https://www.joedog.org/siege-manual/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Test a URL with default settings:

`siege {{https://example.com}}`

- EN (no matching Chinese example): Test a list of URLs:

`siege --file {{path/to/url_list.txt}}`

- EN (no matching Chinese example): Test list of URLs in a random order (Simulates internet traffic):

`siege --internet --file {{path/to/url_list.txt}}`

- EN (no matching Chinese example): Benchmark a list of URLs (without waiting between requests):

`siege --benchmark --file {{path/to/url_list.txt}}`

- EN (no matching Chinese example): Set the amount of concurrent connections:

`siege --concurrent={{50}} --file {{path/to/url_list.txt}}`

- EN (no matching Chinese example): Set how long for the siege to run for:

`siege --time={{30s}} --file {{path/to/url_list.txt}}`
