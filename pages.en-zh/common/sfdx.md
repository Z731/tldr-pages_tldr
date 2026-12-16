# sfdx

## English introduction

> Command-line tool for development and build automation with a Salesforce organization.
> More information: <https://developer.salesforce.com/tools/sfdxcli>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Authorize a Salesforce Organization:

`sfdx force:auth:web:login --setalias {{organization}} --instanceurl {{organization_url}}`

- EN (no matching Chinese example): List all authorized organizations:

`sfdx force:org:list`

- EN (no matching Chinese example): Open a specific organization in the default web browser:

`sfdx force:org:open --targetusername {{organization}}`

- EN (no matching Chinese example): Display information about a specific organization:

`sfdx force:org:display --targetusername {{organization}}`

- EN (no matching Chinese example): Push source metadata to an Organization:

`sfdx force:source:push --targetusername {{organization}}`

- EN (no matching Chinese example): Pull source metadata from an Organization:

`sfdx force:source:pull --targetusername {{organization}}`

- EN (no matching Chinese example): Generate a password for the organization's logged-in user:

`sfdx force:user:password:generate --targetusername {{organization}}`

- EN (no matching Chinese example): Assign a permission set for the organization's logged-in user:

`sfdx force:user:permset:assign --permsetname {{permission_set_name}} --targetusername {{organization}}`
