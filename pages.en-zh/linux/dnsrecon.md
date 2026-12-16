# dnsrecon

## English introduction

> DNS enumeration tool.
> More information: <https://github.com/darkoperator/dnsrecon>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Scan a domain and save the results to a SQLite database:

`dnsrecon --domain {{example.com}} --db {{path/to/database.sqlite}}`

- EN (no matching Chinese example): Scan a domain, specifying the nameserver and performing a zone transfer:

`dnsrecon --domain {{example.com}} --name_server {{nameserver.example.com}} --type axfr`

- EN (no matching Chinese example): Scan a domain, using a brute-force attack and a dictionary of subdomains and hostnames:

`dnsrecon --domain {{example.com}} --dictionary {{path/to/dictionary.txt}} --type brt`

- EN (no matching Chinese example): Scan a domain, performing a reverse lookup of IP ranges from the SPF record and saving the results to a JSON file:

`dnsrecon --domain {{example.com}} -s --json`

- EN (no matching Chinese example): Scan a domain, performing a Google enumeration and saving the results to a CSV file:

`dnsrecon --domain {{example.com}} -g --csv`

- EN (no matching Chinese example): Scan a domain, performing DNS cache snooping:

`dnsrecon --domain {{example.com}} --type snoop --name_server {{nameserver.example.com}} --dictionary {{path/to/dictionary.txt}}`

- EN (no matching Chinese example): Scan a domain, performing zone walking:

`dnsrecon --domain {{example.com}} --type zonewalk`
