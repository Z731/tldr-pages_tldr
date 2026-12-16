# varnishlog

## English introduction

> Display Varnish logs.
> More information: <https://varnish-cache.org/docs/trunk/reference/varnishlog.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display logs in real time:

`varnishlog`

- EN (no matching Chinese example): Only display requests to a specific domain:

`varnishlog -q 'ReqHeader eq "Host: {{example.com}}"'`

- EN (no matching Chinese example): Only display POST requests:

`varnishlog -q 'ReqMethod eq "{{POST}}"'`

- EN (no matching Chinese example): Only display requests to a specific path:

`varnishlog -q 'ReqURL eq "{{/path}}"'`

- EN (no matching Chinese example): Only display requests to paths matching a regular expression:

`varnishlog -q 'ReqURL ~ "{{regex}}"'`
