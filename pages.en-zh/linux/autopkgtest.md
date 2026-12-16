# autopkgtest

## English introduction

> Run tests on Debian packages.
> More information: <https://wiki.debian.org/ContinuousIntegration/autopkgtest>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Build the package in the current directory and run all tests directly on the system:

`autopkgtest -- {{null}}`

- EN (no matching Chinese example): Run a specific test for the package in the current directory:

`autopkgtest --test-name={{test_name}} -- {{null}}`

- EN (no matching Chinese example): Download and build a specific package with `apt-get`, then run all tests:

`autopkgtest {{package}} -- {{null}}`

- EN (no matching Chinese example): Test the package in the current directory using a new root directory:

`autopkgtest -- {{chroot}} {{path/to/new/root}}`

- EN (no matching Chinese example): Test the package in the current directory without rebuilding it:

`autopkgtest --no-built-binaries -- {{null}}`
