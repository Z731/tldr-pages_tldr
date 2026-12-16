# docker

## English

> Manage Docker containers and images.
> Some subcommands such as `docker run` have their own usage documentation.
> More information: <https://docs.docker.com/engine/reference/commandline/cli/>.

- List all docker containers (running and stopped):

`docker ps --all`

- Start a container from an image, with a custom name:

`docker run --name {{container_name}} {{image}}`

- Start or stop an existing container:

`docker {{start|stop}} {{container_name}}`

- Pull an image from a docker registry:

`docker pull {{image}}`

- Display the list of already downloaded images:

`docker images`

- Open a shell inside a running container:

`docker exec -it {{container_name}} {{sh}}`

- Remove a stopped container:

`docker rm {{container_name}}`

- Fetch and follow the logs of a container:

`docker logs -f {{container_name}}`

## 中文

> 管理 Docker 容器和镜像。
> 此命令也有关于其子命令的文件，例如：`docker run`.
> 更多信息：<https://docs.docker.com/engine/reference/commandline/cli/>.

- 列出目前正在运行的 docker 容器：

`docker ps`

- 列出所有 docker 容器（包括停止的容器）：

`docker ps -a`

- 透过镜像启动容器，并为容器命名：

`docker run --name {{容器名称}} {{镜像}}`

- 启动或停止现有容器：

`docker {{start|stop}} {{容器名称}}`

- 从 docker registry 中拉取镜像：

`docker pull {{镜像}}`

- 从正在运行的容器内打开一个 shell：

`docker exec -it {{容器名称}} {{sh}}`

- 删除一个停止的容器：

`docker rm {{容器名称}}`

- 获取并查看容器的日志：

`docker logs -f {{容器名称}}`
