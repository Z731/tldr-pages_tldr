# xml transform

## English introduction

> Transform XML documents using XSLT.
> More information: <https://xmlstar.sourceforge.net/docs.php>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Transform an XML document using an XSL stylesheet, passing one XPATH parameter and one literal string parameter:

`xml transform {{path/to/stylesheet.xsl}} -p "{{Count='count(/xml/table/rec)'}}" -s {{Text="Count="}} {{path/to/input.xml|URI}}`

- EN (no matching Chinese example): Display help for the `transform` subcommand:

`xml transform --help`
