# makepkg

## English introduction

> Create a package which can be used with `pacman`.
> Uses the `PKGBUILD` file in the current working directory by default.
> More information: <https://man.archlinux.org/man/makepkg.8>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Make a package:

`makepkg`

- EN (no matching Chinese example): Make a package and install its dependencies:

`makepkg --syncdeps`

- EN (no matching Chinese example): Make a package, install its dependencies then install it to the system:

`makepkg --syncdeps --install`

- EN (no matching Chinese example): Make a package, but skip checking the source's hashes:

`makepkg --skipchecksums`

- EN (no matching Chinese example): Clean up work directories after a successful build:

`makepkg --clean`

- EN (no matching Chinese example): Verify the hashes of the sources:

`makepkg --verifysource`

- EN (no matching Chinese example): Generate and save the source information into `.SRCINFO`:

`makepkg --printsrcinfo > .SRCINFO`
