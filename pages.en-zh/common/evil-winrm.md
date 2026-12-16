# evil-winrm

## English introduction

> Windows Remote Management (WinRM) shell for pentesting.
> Once connected, we get a PowerShell prompt on the target host.
> More information: <https://github.com/Hackplayers/evil-winrm>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Connect to a host:

`evil-winrm --ip {{ip}} --user {{user}} --password {{password}}`

- EN (no matching Chinese example): Connect to a host, passing the password hash:

`evil-winrm --ip {{ip}} --user {{user}} --hash {{nt_hash}}`

- EN (no matching Chinese example): Connect to a host, specifying directories for scripts and executables:

`evil-winrm --ip {{ip}} --user {{user}} --password {{password}} --scripts {{path/to/scripts}} --executables {{path/to/executables}}`

- EN (no matching Chinese example): Connect to a host, using SSL:

`evil-winrm --ip {{ip}} --user {{user}} --password {{password}} --ssl --pub-key {{path/to/pubkey}} --priv-key {{path/to/privkey}}`

- EN (no matching Chinese example): Upload a file to the host:

`PS > upload {{path/to/local/file}} {{path/to/remote/file}}`

- EN (no matching Chinese example): Get a list of loaded PowerShell functions:

`PS > menu`

- EN (no matching Chinese example): Load a PowerShell script from the `--scripts` directory:

`PS > {{script.ps1}}`

- EN (no matching Chinese example): Invoke a binary on the host from the `--executables` directory:

`PS > Invoke-Binary {{binary.exe}}`
