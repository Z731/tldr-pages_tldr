# aws ecr

## English introduction

> Push, pull, and manage container images.
> More information: <https://awscli.amazonaws.com/v2/documentation/api/latest/reference/ecr/index.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Authenticate Docker with the default registry (username is AWS):

`aws ecr get-login-password --region {{region}} | {{docker login}} --username AWS --password-stdin {{aws_account_id}}.dkr.ecr.{{region}}.amazonaws.com`

- EN (no matching Chinese example): Create a repository:

`aws ecr create-repository --repository-name {{repository}} --image-scanning-configuration scanOnPush={{true|false}} --region {{region}}`

- EN (no matching Chinese example): Tag a local image for ECR:

`docker tag {{container_name}}:{{tag}} {{aws_account_id}}.dkr.ecr.{{region}}.amazonaws.com/{{container_name}}:{{tag}}`

- EN (no matching Chinese example): Push an image to a repository:

`docker push {{aws_account_id}}.dkr.ecr.{{region}}.amazonaws.com/{{container_name}}:{{tag}}`

- EN (no matching Chinese example): Pull an image from a repository:

`docker pull {{aws_account_id}}.dkr.ecr.{{region}}.amazonaws.com/{{container_name}}:{{tag}}`

- EN (no matching Chinese example): Delete an image from a repository:

`aws ecr batch-delete-image  --repository-name {{repository}} --image-ids imageTag={{latest}}`

- EN (no matching Chinese example): Delete a repository:

`aws ecr delete-repository --repository-name {{repository}} --force`

- EN (no matching Chinese example): List images within a repository:

`aws ecr list-images --repository-name {{repository}}`
