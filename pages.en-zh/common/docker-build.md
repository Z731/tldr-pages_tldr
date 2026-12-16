# docker build

## English

> Build an image from a Dockerfile.
> More information: <https://docs.docker.com/engine/reference/commandline/build/>.

- Build a docker image using the Dockerfile in the current directory:

`docker build .`

- Build a docker image from a Dockerfile at a specified URL:

`docker build {{github.com/creack/docker-firefox}}`

- Build a docker image and tag it:

`docker build --tag {{name:tag}} .`

- Build a docker image with no build context:

`docker build --tag {{name:tag}} - < {{Dockerfile}}`

- Do not use the cache when building the image:

`docker build --no-cache --tag {{name:tag}} .`

- Build a docker image using a specific Dockerfile:

`docker build --file {{Dockerfile}} .`

- Build with custom build-time variables:

`docker build --build-arg {{HTTP_PROXY=https://10.20.30.2:1234}} --build-arg {{FTP_PROXY=https://40.50.60.5:4567}} .`

## 中文

> 从 Dockerfile 打包镜像。
> 更多信息：<https://docs.docker.com/engine/reference/commandline/build/>.

- 使用当前目录下的 Dockerfile 打包一个 docker 镜像：

`docker build .`

- 从指定 URL 的 Dockerfile 打包 docker 镜像：

`docker build {{github.com/creack/docker-firefox}}`

- 打包一个 docker 镜像并指定镜像的标签：

`docker build --tag {{name:tag}} .`

- 打包一个没有上下文的 docker 镜像：

`docker build --tag {{name:tag}} - < {{Dockerfile}}`

- 打包镜像时不使用缓存：

`docker build --no-cache --tag {{name:tag}} .`

- 使用指定的 Dockerfile 打包一个 docker 镜像：

`docker build --file {{Dockerfile}} .`

- 传入自定义变量用于打包：

`docker build --build-arg {{HTTP_PROXY=https://10.20.30.2:1234}} --build-arg {{FTP_PROXY=https://40.50.60.5:4567}} .`
