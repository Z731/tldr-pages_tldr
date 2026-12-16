# odps tunnel

## English introduction

> Data tunnel in ODPS (Open Data Processing Service).
> See also `odps`.
> More information: <https://www.alibabacloud.com/help/doc-detail/27971.htm>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Download table to local file:

`tunnel download {{table_name}} {{path/to/file}};`

- EN (no matching Chinese example): Upload local file to a table partition:

`tunnel upload {{path/to/file}} {{table_name}}/{{partition_spec}};`

- EN (no matching Chinese example): Upload table specifying field and record delimiters:

`tunnel upload {{path/to/file}} {{table_name}} -fd {{field_delim}} -rd {{record_delim}};`

- EN (no matching Chinese example): Upload table using multiple threads:

`tunnel upload {{path/to/file}} {{table_name}} -threads {{num}};`
