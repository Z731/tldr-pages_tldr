# dig

## English introduction

> DNS lookup utility.
> More information: <https://manned.org/dig>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Lookup the IP(s) associated with a hostname (A records):

`dig +short {{example.com}}`

- EN (no matching Chinese example): Get a detailed answer for a given domain (A records):

`dig +noall +answer {{example.com}}`

- EN (no matching Chinese example): Query a specific DNS record type associated with a given domain name:

`dig +short {{example.com}} {{A|MX|TXT|CNAME|NS}}`

- EN (no matching Chinese example): Get all types of records for a given domain name:

`dig {{example.com}} ANY`

- EN (no matching Chinese example): Specify an alternate DNS server to query:

`dig @{{8.8.8.8}} {{example.com}}`

- EN (no matching Chinese example): Perform a reverse DNS lookup on an IP address (PTR record):

`dig -x {{8.8.8.8}}`

- EN (no matching Chinese example): Find authoritative name servers for the zone and display SOA records:

`dig +nssearch {{example.com}}`

- EN (no matching Chinese example): Perform iterative queries and display the entire trace path to resolve a domain name:

`dig +trace {{example.com}}`
