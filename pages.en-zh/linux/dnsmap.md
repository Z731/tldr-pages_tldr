# dnsmap

## English introduction

> The dnsmap command scans a domain for common subdomains e.g. smtp.domain.org.
> More information: <https://github.com/resurrecting-open-source-projects/dnsmap>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Scan for subdomains using the internal wordlist:

`dnsmap {{example.com}}`

- EN (no matching Chinese example): Specify a list of subdomains to check for:

`dnsmap {{example.com}} -w {{path/to/wordlist.txt}}`

- EN (no matching Chinese example): Store results to a CSV file:

`dnsmap {{example.com}} -c {{path/to/file.csv}}`

- EN (no matching Chinese example): Ignore 2 IPs that are false positives (up to 5 possible):

`dnsmap {{example.com}} -i {{123.45.67.89,98.76.54.32}}`
