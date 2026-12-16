# xml canonic

## English introduction

> Make XML documents canonical.
> More information: <https://xmlstar.sourceforge.net/docs.php>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Make an XML document canonical, preserving comments:

`xml canonic {{path/to/input.xml|URI}} > {{path/to/output.xml}}`

- EN (no matching Chinese example): Make an XML document canonical, removing comments:

`xml canonic --without-comments {{path/to/input.xml|URI}} > {{path/to/output.xml}}`

- EN (no matching Chinese example): Make XML exclusively canonical, using an XPATH from a file, preserving comments:

`xml canonic --exc-with-comments {{path/to/input.xml|URI}} {{path/to/c14n.xpath}}`

- EN (no matching Chinese example): Display help for the `canonic` subcommand:

`xml canonic --help`
