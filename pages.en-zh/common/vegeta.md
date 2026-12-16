# vegeta

## English introduction

> A command-line utility and a library for HTTP load testing.
> See also `ab`.
> More information: <https://github.com/tsenart/vegeta>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Launch an attack lasting 30 seconds:

`echo "{{GET https://example.com}}" | vegeta attack -duration={{30s}}`

- EN (no matching Chinese example): Launch an attack on a server with a self-signed HTTPS certificate:

`echo "{{GET https://example.com}}" | vegeta attack -insecure -duration={{30s}}`

- EN (no matching Chinese example): Launch an attack with a rate of 10 requests per second:

`echo "{{GET https://example.com}}" | vegeta attack -duration={{30s}} -rate={{10}}`

- EN (no matching Chinese example): Launch an attack and display a report:

`echo "{{GET https://example.com}}" | vegeta attack -duration={{30s}} | vegeta report`

- EN (no matching Chinese example): Launch an attack and plot the results on a graph (latency over time):

`echo "{{GET https://example.com}}" | vegeta attack -duration={{30s}} | vegeta plot > {{path/to/results.html}}`

- EN (no matching Chinese example): Launch an attack against multiple URLs from a file:

`vegeta attack -duration={{30s}} -targets={{requests.txt}} | vegeta report`
