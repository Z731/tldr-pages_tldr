# ganache-cli

## English introduction

> Command-line version of Ganache, your personal blockchain for Ethereum development.
> More information: <https://www.trufflesuite.com/ganache>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run Ganache:

`ganache-cli`

- EN (no matching Chinese example): Run Ganache with a specific number of accounts:

`ganache-cli --accounts={{number_of_accounts}}`

- EN (no matching Chinese example): Run Ganache and lock available accounts by default:

`ganache-cli --secure`

- EN (no matching Chinese example): Run Ganache server and unlock specific accounts:

`ganache-cli --secure --unlock "{{account_private_key1}}" --unlock "{{account_private_key2}}"`

- EN (no matching Chinese example): Run Ganache with a specific account and balance:

`ganache-cli --account="{{account_private_key}},{{account_balance}}"`

- EN (no matching Chinese example): Run Ganache with accounts with a default balance:

`ganache-cli --defaultBalanceEther={{default_balance}}`

- EN (no matching Chinese example): Run Ganache and log all requests to `stdout`:

`ganache-cli --verbose`
