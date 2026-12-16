# gsutil

## English introduction

> The gsutil CLI lets you access Google Cloud Storage from the command line.
> You can use gsutil to do a wide range of bucket and object management tasks.
> More information: <https://cloud.google.com/storage/docs/gsutil>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all buckets in a project you are logged into:

`gsutil ls`

- EN (no matching Chinese example): List the objects in a bucket:

`gsutil ls -r 'gs://{{bucket_name}}/{{prefix}}**'`

- EN (no matching Chinese example): Download an object from a bucket:

`gsutil cp gs://{{bucket_name}}/{{object_name}} {{path/to/save_location}}`

- EN (no matching Chinese example): Upload an object to a bucket:

`gsutil cp {{object_location}} gs://{{destination_bucket_name}}/`

- EN (no matching Chinese example): Rename or move objects in a bucket:

`gsutil mv gs://{{bucket_name}}/{{old_object_name}} gs://{{bucket_name}}/{{new_object_name}}`

- EN (no matching Chinese example): Create a new bucket in the project you are logged into:

`gsutil mb gs://{{bucket_name}}`

- EN (no matching Chinese example): Delete a bucket and remove all the objects in it:

`gsutil rm -r gs://{{bucket_name}}`
