# ledger

## English introduction

> Ledger is a powerful, double-entry accounting system that is accessed from the UNIX command-line.
> More information: <https://www.ledger-cli.org>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Print a balance report showing totals:

`ledger balance --file {{path/to/ledger.journal}}`

- EN (no matching Chinese example): List all postings in Expenses ordered by amount:

`ledger register {{expenses}} --sorted {{amount}}`

- EN (no matching Chinese example): Print total Expenses other than Drinks and Food:

`ledger balance {{Expenses}} and not ({{Drinks}} or {{Food}})`

- EN (no matching Chinese example): Print a budget report:

`ledger budget`

- EN (no matching Chinese example): Print summary information about all the postings:

`ledger stats`
