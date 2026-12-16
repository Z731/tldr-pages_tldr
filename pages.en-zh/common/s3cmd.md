# s3cmd

## English introduction

> Command line tool and client for uploading, retrieving and managing data in S3 compatible object storage.
> More information: <https://s3tools.org/s3cmd>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Invoke configuration/reconfiguration tool:

`s3cmd --configure`

- EN (no matching Chinese example): List Buckets/Folders/Objects:

`s3cmd ls s3://{{bucket|path/to/file}}`

- EN (no matching Chinese example): Create Bucket/Folder:

`s3cmd mb s3://{{bucket}}`

- EN (no matching Chinese example): Download a specific file from a bucket:

`s3cmd get s3://{{bucket_name}}/{{path/to/file}} {{path/to/local_file}}`

- EN (no matching Chinese example): Upload a file to a bucket:

`s3cmd put {{local_file}} s3://{{bucket}}/{{file}}`

- EN (no matching Chinese example): Move an object to a specific bucket location:

`s3cmd mv s3://{{src_bucket}}/{{src_object}} s3://{{dst_bucket}}/{{dst_object}}`

- EN (no matching Chinese example): Delete a specific object:

`s3cmd rm s3://{{bucket}}/{{object}}`
