# odps func

## English introduction

> Manage functions in ODPS (Open Data Processing Service).
> See also `odps`.
> More information: <https://www.alibabacloud.com/help/doc-detail/27971.htm>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show functions in the current project:

`list functions;`

- EN (no matching Chinese example): Create a Java function using a `.jar` resource:

`create function {{func_name}} as {{path.to.package.Func}} using '{{package.jar}}';`

- EN (no matching Chinese example): Create a Python function using a `.py` resource:

`create function {{func_name}} as {{script.Func}} using '{{script.py}}';`

- EN (no matching Chinese example): Delete a function:

`drop function {{func_name}};`
