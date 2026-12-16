# docker swarm

## English introduction

> A container orchestration tool.
> More information: <https://docs.docker.com/engine/swarm/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Initialize a swarm cluster:

`docker swarm init`

- EN (no matching Chinese example): Display the token to join a manager or a worker:

`docker swarm join-token {{worker|manager}}`

- EN (no matching Chinese example): Join a new node to the cluster:

`docker swarm join --token {{token}} {{manager_node_url:2377}}`

- EN (no matching Chinese example): Remove a worker from the swarm (run inside the worker node):

`docker swarm leave`

- EN (no matching Chinese example): Display the current CA certificate in PEM format:

`docker swarm ca`

- EN (no matching Chinese example): Rotate the current CA certificate and display the new certificate:

`docker swarm ca --rotate`

- EN (no matching Chinese example): Change the valid period for node certificates:

`docker swarm update --cert-expiry {{hours}}h{{minutes}}m{{seconds}}s`
