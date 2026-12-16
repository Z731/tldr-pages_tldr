# amass enum

## English introduction

> Find subdomains of a domain.
> More information: <https://github.com/OWASP/Amass/blob/master/doc/user_guide.md#the-enum-subcommand>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Passively find subdomains of a domain:

`amass enum -passive -d {{domain_name}}`

- EN (no matching Chinese example): Find subdomains of a domain and actively verify them attempting to resolve the found subdomains:

`amass enum -active -d {{domain_name}} -p {{80,443,8080}}`

- EN (no matching Chinese example): Do a brute force search for subdomains:

`amass enum -brute -d {{domain_name}}`

- EN (no matching Chinese example): Save the results to a text file:

`amass enum -o {{output_file}} -d {{domain_name}}`

- EN (no matching Chinese example): Save the results to a database:

`amass enum -o {{output_file}} -dir {{path/to/database_directory}}`
