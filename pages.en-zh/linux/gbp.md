# gbp

## English introduction

> A system to integrate the Debian package build system with Git.
> More information: <https://honk.sigxcpu.org/projects/git-buildpackage/manual-html/gbp.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Convert an existing Debian package to gbp:

`gbp import-dsc {{path/to/package.dsc}}`

- EN (no matching Chinese example): Build the package in the current directory using the default builder (`debuild`):

`gbp buildpackage -jauto -us -uc`

- EN (no matching Chinese example): Build a package in a `pbuilder` environment for Debian Bullseye:

`DIST={{bullseye}} ARCH={{amd64}} gbp buildpackage -jauto -us -uc --git-builder={{git-pbuilder}}`

- EN (no matching Chinese example): Specify a package to be a source-only upload in the `.changes` file (see https://wiki.debian.org/SourceOnlyUpload):

`gbp buildpackage -jauto -us -uc --changes-options={{-S}}`

- EN (no matching Chinese example): Import a new upstream release:

`gbp import-orig --pristine-tar {{path/to/package.tar.gz}}`
