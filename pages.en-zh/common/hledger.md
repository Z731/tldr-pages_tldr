# hledger

## English introduction

> A plain text accounting software for the command-line.
> More information: <https://hledger.org>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Add transactions to your journal interactively:

`hledger add`

- EN (no matching Chinese example): Show the account hierarchy, using a specific journal file:

`hledger --file {{path/to/file.journal}} accounts --tree`

- EN (no matching Chinese example): Show a monthly income statement:

`hledger incomestatement --monthly --depth 2`

- EN (no matching Chinese example): Print the amount of cash spent on food:

`hledger print assets:cash | hledger -f- -I balance expenses:food --depth 2`
