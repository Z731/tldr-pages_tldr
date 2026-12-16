# amass db

## English introduction

> Interact with an Amass database.
> More information: <https://github.com/OWASP/Amass/blob/master/doc/user_guide.md#the-db-subcommand>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all performed enumerations in the database:

`amass db -dir {{path/to/database_directory}} -list`

- EN (no matching Chinese example): Show results for a specified enumeration index and domain name:

`amass db -dir {{path/to/database_directory}} -d {{domain_name}} -enum {{index_from_list}} -show`

- EN (no matching Chinese example): List all found subdomains of a domain within an enumeration:

`amass db -dir {{path/to/database_directory}} -d {{domain_name}} -enum {{index_from_list}} -names`

- EN (no matching Chinese example): Show a summary of the found subdomains within an enumeration:

`amass db -dir {{path/to/database_directory}} -d {{domain_name}} -enum {{index_from_list}} -summary`
