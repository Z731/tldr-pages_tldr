# docker inspect

## English introduction

> Return low-level information on Docker objects.
> More information: <https://docs.docker.com/engine/reference/commandline/inspect/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show help:

`docker inspect`

- EN (no matching Chinese example): Display information about a container, image, or volume using a name or ID:

`docker inspect {{container|image|ID}}`

- EN (no matching Chinese example): Display a container's IP address:

`docker inspect --format='{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' {{container}}`

- EN (no matching Chinese example): Display the path to the container's log file:

`docker inspect --format='{{.LogPath}}' {{container}}`

- EN (no matching Chinese example): Display the image name of the container:

`docker inspect --format='{{.Config.Image}}' {{container}}`

- EN (no matching Chinese example): Display the configuration information as JSON:

`docker inspect --format='{{json .Config}}' {{container}}`

- EN (no matching Chinese example): Display all port bindings:

`docker inspect --format='{{range $p, $conf := .NetworkSettings.Ports}} {{$p}} -> {{(index $conf 0).HostPort}} {{end}}' {{container}}`
