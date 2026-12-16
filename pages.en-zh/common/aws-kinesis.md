# aws kinesis

## English introduction

> Official AWS CLI for Amazon Kinesis streaming data services.
> More information: <https://docs.aws.amazon.com/cli/latest/reference/kinesis/index.html#cli-aws-kinesis>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show all streams in the account:

`aws kinesis list-streams`

- EN (no matching Chinese example): Write one record to a Kinesis stream:

`aws kinesis put-record --stream-name {{name}} --partition-key {{key}} --data {{base64_encoded_message}}`

- EN (no matching Chinese example): Write a record to a Kinesis stream with inline base64 encoding:

`aws kinesis put-record --stream-name {{name}} --partition-key {{key}} --data "$( echo "{{my raw message}}" | base64 )"`

- EN (no matching Chinese example): List the shards available on a stream:

`aws kinesis list-shards --stream-name {{name}}`

- EN (no matching Chinese example): Get a shard iterator for reading from the oldest message in a stream's shard:

`aws kinesis get-shard-iterator --shard-iterator-type TRIM_HORIZON --stream-name {{name}} --shard-id {{id}}`

- EN (no matching Chinese example): Read records from a shard, using a shard iterator:

`aws kinesis get-records --shard-iterator {{iterator}}`
