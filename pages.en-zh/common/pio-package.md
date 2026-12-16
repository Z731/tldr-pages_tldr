# pio package

## English introduction

> Manage packages in the registry.
> Packages can only be removed within 72 hours (3 days) from the date that they are published.
> More information: <https://docs.platformio.org/en/latest/core/userguide/package/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a package tarball from the current directory:

`pio package pack --output {{path/to/package.tar.gz}}`

- EN (no matching Chinese example): Create and publish a package tarball from the current directory:

`pio package publish`

- EN (no matching Chinese example): Publish the current directory and restrict public access to it:

`pio package publish --private`

- EN (no matching Chinese example): Publish a package:

`pio package publish {{path/to/package.tar.gz}}`

- EN (no matching Chinese example): Publish a package with a custom release date (UTC):

`pio package publish {{path/to/package.tar.gz}} --released-at "{{2021-04-08 21:15:38}}"`

- EN (no matching Chinese example): Remove all versions of a published package from the registry:

`pio package unpublish {{package_name}}`

- EN (no matching Chinese example): Remove a specific version of a published package from the registry:

`pio package unpublish {{package_name}}@{{version}}`

- EN (no matching Chinese example): Undo the removal, putting all versions or a specific version of the package back into the registry:

`pio package unpublish --undo {{package_name}}@{{version}}`
