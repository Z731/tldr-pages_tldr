# rpm

## English introduction

> RPM Package Manager.
> For equivalent commands in other package managers, see <https://wiki.archlinux.org/title/Pacman/Rosetta>.
> More information: <https://rpm.org/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show version of httpd package:

`rpm --query {{httpd}}`

- EN (no matching Chinese example): List versions of all matching packages:

`rpm --query --all '{{mariadb*}}'`

- EN (no matching Chinese example): Forcibly install a package regardless of currently installed versions:

`rpm --upgrade {{package_name.rpm}} --force`

- EN (no matching Chinese example): Identify owner of a file and show version of the package:

`rpm --query --file {{/etc/postfix/main.cf}}`

- EN (no matching Chinese example): List package-owned files:

`rpm --query --list {{kernel}}`

- EN (no matching Chinese example): Show scriptlets from an RPM file:

`rpm --query --package --scripts {{package_name.rpm}}`

- EN (no matching Chinese example): Show changed, missing and/or incorrectly installed files of matching packages:

`rpm --verify --all '{{php-*}}'`

- EN (no matching Chinese example): Display the changelog of a specific package:

`rpm --query --changelog {{package_name}}`
