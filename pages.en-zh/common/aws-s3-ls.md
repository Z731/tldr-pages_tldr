# aws s3 ls

## English introduction

> List AWS S3 buckets, folders (prefixes), and files (objects).
> More information: <https://awscli.amazonaws.com/v2/documentation/api/latest/reference/s3/ls.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all buckets:

`aws s3 ls`

- EN (no matching Chinese example): List files and folders in the root of a bucket (`s3://` is optional):

`aws s3 ls s3://{{bucket_name}}`

- EN (no matching Chinese example): List files and folders directly inside a directory:

`aws s3 ls {{bucket_name}}/{{path/to/directory}}/`

- EN (no matching Chinese example): List all files in a bucket:

`aws s3 ls --recursive {{bucket_name}}`

- EN (no matching Chinese example): List all files in a path with a given prefix:

`aws s3 ls --recursive {{bucket_name}}/{{path/to/directory/}}{{prefix}}`

- EN (no matching Chinese example): Display help:

`aws s3 ls help`
