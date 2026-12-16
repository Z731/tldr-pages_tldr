# aws s3 presign

## English introduction

> Generate pre-signed URLs for Amazon S3 objects.
> More information: <https://awscli.amazonaws.com/v2/documentation/api/latest/reference/s3/presign.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Generate a pre-signed URL for a specific S3 object that is valid for one hour:

`aws s3 presign s3://{{bucket_name}}/{{path/to/file}}`

- EN (no matching Chinese example): Generate a pre-signed URL valid for a specific lifetime:

`aws s3 presign s3://{{bucket_name}}/{{path/to/file}} --expires-in {{duration_in_seconds}}`

- EN (no matching Chinese example): Display help:

`aws s3 presign help`
