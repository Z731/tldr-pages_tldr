# xml select

## English introduction

> Select from XML documents using XPATHs.
> Tip: use `xml elements` to display the XPATHs of an XML document.
> More information: <https://xmlstar.sourceforge.net/docs.php>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Select all elements matching "XPATH1" and print the value of their sub-element "XPATH2":

`xml select --template --match "{{XPATH1}}" --value-of "{{XPATH2}}" {{path/to/input.xml|URI}}`

- EN (no matching Chinese example): Match  "XPATH1" and print the value of "XPATH2" as text with new-lines:

`xml select --text --template --match "{{XPATH1}}" --value-of "{{XPATH2}}" --nl {{path/to/input.xml|URI}}`

- EN (no matching Chinese example): Count the elements of "XPATH1":

`xml select --template --value-of "count({{XPATH1}})" {{path/to/input.xml|URI}}`

- EN (no matching Chinese example): Count all nodes in one or more XML documents:

`xml select --text --template --inp-name --output " " --value-of "count(node())" --nl {{path/to/input1.xml|URI}} {{path/to/input2.xml|URI}}`

- EN (no matching Chinese example): Display help for the `select` subcommand:

`xml select --help`
