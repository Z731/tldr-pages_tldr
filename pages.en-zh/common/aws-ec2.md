# aws ec2

## English introduction

> CLI for AWS EC2.
> Provides secure and resizable computing capacity in the AWS cloud to enable faster development and deployment of applications.
> More information: <https://awscli.amazonaws.com/v2/documentation/api/latest/reference/ec2/index.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display information about a specific instance:

`aws ec2 describe-instances --instance-ids {{instance_id}}`

- EN (no matching Chinese example): Display information about all instances:

`aws ec2 describe-instances`

- EN (no matching Chinese example): Display information about all EC2 volumes:

`aws ec2 describe-volumes`

- EN (no matching Chinese example): Delete an EC2 volume:

`aws ec2 delete-volume --volume-id {{volume_id}}`

- EN (no matching Chinese example): Create a snapshot from an EC2 volume:

`aws ec2 create-snapshot --volume-id {{volume_id}}`

- EN (no matching Chinese example): List available AMIs (Amazon Machine Images):

`aws ec2 describe-images`

- EN (no matching Chinese example): Show list of all available EC2 commands:

`aws ec2 help`

- EN (no matching Chinese example): Show help for specific EC2 subcommand:

`aws ec2 {{subcommand}} help`
