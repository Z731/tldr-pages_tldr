# vt

## English introduction

> Command-line interface for VirusTotal.
> API key from a VirusTotal account is required for this command.
> More information: <https://github.com/VirusTotal/vt-cli>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Scan a specific file for viruses:

`vt scan file {{path/to/file}}`

- EN (no matching Chinese example): Scan a URL for viruses:

`vt scan url {{url}}`

- EN (no matching Chinese example): Display information from a specific analysis:

`vt analysis {{file_id|analysis_id}}`

- EN (no matching Chinese example): Download files in encrypted `.zip` format (requires premium account):

`vt download {{file_id}} --output {{path/to/directory}} --zip --zip-password {{password}}`

- EN (no matching Chinese example): Initialize or re-initialize `vt` to enter API key interactively:

`vt init`

- EN (no matching Chinese example): Display information about a domain:

`vt domain {{url}}`

- EN (no matching Chinese example): Display information for a specific URL:

`vt url {{url}}`

- EN (no matching Chinese example): Display information for a specific IP address:

`vt domain {{ip_address}}`
