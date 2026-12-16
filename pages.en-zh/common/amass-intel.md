# amass intel

## English introduction

> Collect open source intel on an organisation like root domains and ASNs.
> More information: <https://github.com/OWASP/Amass/blob/master/doc/user_guide.md#the-intel-subcommand>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Find root domains in an IP address range:

`amass intel -addr {{192.168.0.1-254}}`

- EN (no matching Chinese example): Use active recon methods:

`amass intel -active -addr {{192.168.0.1-254}}`

- EN (no matching Chinese example): Find root domains related to a domain:

`amass intel -whois -d {{domain_name}}`

- EN (no matching Chinese example): Find ASNs belonging to an organisation:

`amass intel -org {{organisation_name}}`

- EN (no matching Chinese example): Find root domains belonging to a given Autonomous System Number:

`amass intel -asn {{asn}}`

- EN (no matching Chinese example): Save results to a text file:

`amass intel -o {{output_file}} -whois -d {{domain_name}}`
