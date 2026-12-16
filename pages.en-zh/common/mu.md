# mu

## English introduction

> Index and search emails from a local Maildir.
> More information: <https://man.cx/mu>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Initialize the email database, optionally specifying the Maildir directory and email addresses:

`mu init --maildir={{path/to/directory}} --my-address={{name@example.com}}`

- EN (no matching Chinese example): Index new emails:

`mu index`

- EN (no matching Chinese example): Find messages using a specific keyword (in message body, subject, sender, ...):

`mu find {{keyword}}`

- EN (no matching Chinese example): Find messages to Alice with subject `jellyfish` containing the words `apples` or `oranges`:

`mu find to:{{alice}} subject:{{jellyfish}} {{apples}} OR {{oranges}}`

- EN (no matching Chinese example): Find unread messages about words starting with `soc` (the `*` only works at the end of the search term) in the Sent Items folder:

`mu find 'subject:{{soc}}*' flag:{{unread}} maildir:'/{{Sent Items}}'`

- EN (no matching Chinese example): Find messages from Sam with attached images, between 2 KiB and 2 MiB, written in 2021:

`mu find 'mime:{{image/*}} size:{{2k..2m}} date:{{20210101..20211231}} from:{{sam}}`

- EN (no matching Chinese example): List contacts with `Bob` in either name or email address:

`mu cfind {{Bob}}`
