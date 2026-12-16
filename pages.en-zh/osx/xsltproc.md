# xsltproc

## English introduction

> Transform XML with XSLT to produce output (usually HTML or XML).
> More information: <https://www.xmlsoft.org/xslt/xsltproc.html>.

## 中文介绍

> 用 XSLT 转换 XML 以生成输出（通常是 HTML 或 XML）。
> 更多信息：<https://www.xmlsoft.org/xslt/xsltproc.html>.

## Command examples

- EN: Transform an XML file with a specific XSLT stylesheet:

`xsltproc --output {{output.html}} {{stylesheet.xslt}} {{xmlfile.xml}}`

- 中文：使用特定的 XSLT 样式表转换 XML 文件：

`xsltproc --output {{输出.html}} {{样式表.xslt}} {{xml 文件.xml}}`

- EN: Pass a value to a parameter in the stylesheet:

`xsltproc --output {{output.html}} --stringparam "{{name}}" "{{value}}" {{stylesheet.xslt}} {{xmlfile.xml}}`

- 中文：将值传递给样式表中的参数：

`xsltproc --output {{输出.html}} --stringparam {{键名}} {{值}} {{样式表.xslt}} {{xml 文件.xml}}`
