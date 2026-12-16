# gobuster

## English introduction

> Brute-forces hidden paths on web servers and more.
> More information: <https://github.com/OJ/gobuster>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Discover directories and files that match in the wordlist:

`gobuster dir --url {{https://example.com/}} --wordlist {{path/to/file}}`

- EN (no matching Chinese example): Discover subdomains:

`gobuster dns --domain {{example.com}} --wordlist {{path/to/file}}`

- EN (no matching Chinese example): Discover Amazon S3 buckets:

`gobuster s3 --wordlist {{path/to/file}}`

- EN (no matching Chinese example): Discover other virtual hosts on the server:

`gobuster vhost --url {{https://example.com/}} --wordlist {{path/to/file}}`

- EN (no matching Chinese example): Fuzz the value of a parameter:

`gobuster fuzz --url {{https://example.com/?parameter=FUZZ}} --wordlist {{path/to/file}}`

- EN (no matching Chinese example): Fuzz the name of a parameter:

`gobuster fuzz --url {{https://example.com/?FUZZ=value}} --wordlist {{path/to/file}}`
