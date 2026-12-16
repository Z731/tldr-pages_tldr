# subfinder

## English introduction

> A subdomain discovery tool that discovers valid subdomains for websites.
> Designed as a passive framework to be useful for bug bounties and safe for penetration testing.
> More information: <https://github.com/subfinder/subfinder>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Find subdomains for a specific domain:

`subfinder -d {{example.com}}`

- EN (no matching Chinese example): Show only the subdomains found:

`subfinder --silent -d {{example.com}}`

- EN (no matching Chinese example): Use a brute-force attack to find subdomains:

`subfinder -d {{example.com}} -b`

- EN (no matching Chinese example): Remove wildcard subdomains:

`subfinder -nW -d {{example.com}}`

- EN (no matching Chinese example): Use a given comma-separated list of resolvers:

`subfinder -r {{8.8.8.8}},{{1.1.1.1}} -d {{example.com}}`
