# puppet agent

## English introduction

> Retrieves the client configuration from a Puppet server and applies it to the local host.
> More information: <https://puppet.com/docs/puppet/7/man/agent.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Register a node at a Puppet server and apply the received catalog:

`puppet agent --test --server {{puppetserver_fqdn}} --serverport {{port}} --waitforcert {{poll_time}}`

- EN (no matching Chinese example): Run the agent in the background (uses settings from `puppet.conf`):

`puppet agent`

- EN (no matching Chinese example): Run the agent once in the foreground, then exit:

`puppet agent --test`

- EN (no matching Chinese example): Run the agent in dry-mode:

`puppet agent --test --noop`

- EN (no matching Chinese example): Log every resource being evaluated (even if nothing is being changed):

`puppet agent --test --evaltrace`

- EN (no matching Chinese example): Disable the agent:

`puppet agent --disable "{{message}}"`

- EN (no matching Chinese example): Enable the agent:

`puppet agent --enable`
