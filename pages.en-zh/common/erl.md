# erl

## English introduction

> Run and manage programs in the Erlang programming language.
> More information: <https://www.erlang.org>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Compile and run sequential Erlang program as a common script and then exit:

`erlc {{files}} && erl -noshell '{{mymodule:myfunction(arguments)}}, init:stop().'`

- EN (no matching Chinese example): Connect to a running Erlang node:

`erl -remsh {{nodename}}@{{hostname}} -sname {{custom_shortname}} -hidden -setcookie {{cookie_of_remote_node}}`

- EN (no matching Chinese example): Tell the Erlang shell to load modules from a directory:

`erl -pa {{directory_with_beam_files}}`
