# drill

## English introduction

> Perform various DNS queries.
> More information: <https://manned.org/drill>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Lookup the IP(s) associated with a hostname (A records):

`drill {{example.com}}`

- EN (no matching Chinese example): Lookup the mail server(s) associated with a given domain name (MX record):

`drill mx {{example.com}}`

- EN (no matching Chinese example): Get all types of records for a given domain name:

`drill any {{example.com}}`

- EN (no matching Chinese example): Specify an alternate DNS server to query:

`drill {{example.com}} @{{8.8.8.8}}`

- EN (no matching Chinese example): Perform a reverse DNS lookup on an IP address (PTR record):

`drill -x {{8.8.8.8}}`

- EN (no matching Chinese example): Perform DNSSEC trace from root servers down to a domain name:

`drill -TD {{example.com}}`

- EN (no matching Chinese example): Show DNSKEY record(s) for a domain name:

`drill -s dnskey {{example.com}}`
