# einfo

## English introduction

> Provides the number of records indexed in each field of a given database, the date of the last update of the database, and the available links from the database to other Entrez databases.
> More information: <https://www.ncbi.nlm.nih.gov/books/NBK179288/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Print all database names:

`einfo -dbs`

- EN (no matching Chinese example): Print all information of the protein database in XML format:

`einfo -db {{protein}}`

- EN (no matching Chinese example): Print all fields of the nuccore database:

`einfo -db {{nuccore}} -fields`

- EN (no matching Chinese example): Print all links of the protein database:

`einfo -db {{protein}} -links`
