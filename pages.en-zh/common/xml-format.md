# xml format

## English introduction

> Format an XML document.
> More information: <https://xmlstar.sourceforge.net/docs.php>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Format an XML document, indenting with tabs:

`xml format --indent-tab {{path/to/input.xml|URI}} > {{path/to/output.xml}}`

- EN (no matching Chinese example): Format an HTML document, indenting with 4 spaces:

`xml format --html --indent-spaces {{4}} {{path/to/input.html|URI}} > {{path/to/output.html}}`

- EN (no matching Chinese example): Recover parsable parts of a malformed XML document, without indenting:

`xml format --recover --noindent {{path/to/malformed.xml|URI}} > {{path/to/recovered.xml}}`

- EN (no matching Chinese example): Format an XML document from `stdin`, removing the `DOCTYPE` declaration:

`cat {{path\to\input.xml}} | xml format --dropdtd > {{path/to/output.xml}}`

- EN (no matching Chinese example): Format an XML document, omitting the XML declaration:

`xml format --omit-decl {{path\to\input.xml|URI}} > {{path/to/output.xml}}`

- EN (no matching Chinese example): Display help for the `format` subcommand:

`xml format --help`
