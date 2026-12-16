# minifab

## English introduction

> Utility tool that automates the setup and deployment of Hyperledger Fabric networks.
> More information: <https://github.com/hyperledger-labs/minifabric>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Bring up the default Hyperledger Fabric network:

`minifab up -i {{minifab_version}}`

- EN (no matching Chinese example): Bring down the Hyperledger Fabric network:

`minifab down`

- EN (no matching Chinese example): Install chaincode onto a specified channel:

`minifab install -n {{chaincode_name}}`

- EN (no matching Chinese example): Install a specific chaincode version onto a channel:

`minifab install -n {{chaincode_name}} -v {{chaincode_version}}`

- EN (no matching Chinese example): Initialize the chaincode after installation/upgrade:

`minifab approve,commit,initialize,discover`

- EN (no matching Chinese example): Invoke a chaincode method with the specified arguments:

`minifab invoke -n {{chaincode_name}} -p '"{{method_name}}", "{{arg0}}", "{{arg1}}", ...'`

- EN (no matching Chinese example): Make a query on the ledger:

`minifab blockquery {{block_number}}`

- EN (no matching Chinese example): Quickly run an application:

`minifab apprun -l {{app_programming_langauge}}`
