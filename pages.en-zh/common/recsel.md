# recsel

## English introduction

> Print records from a recfile: a human-editable, plain text database.
> More information: <https://www.gnu.org/software/recutils/manual/recutils.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Extract name and version field:

`recsel -p name,version {{data.rec}}`

- EN (no matching Chinese example): Use "~" to match a string with a given regular expression:

`recsel -e "{{field_name}} ~ '{{regular_expression}}' {{data.rec}}"`

- EN (no matching Chinese example): Use a predicate to match a name and a version:

`recsel -e "name ~ '{{regular_expression}}' && version ~ '{{regular_expression}}'" {{data.rec}}`
