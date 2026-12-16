# pdfgrep

## English

> Search text in PDF files.
> More information: <https://pdfgrep.org>.

- Find lines that match pattern in a PDF:

`pdfgrep {{pattern}} {{file.pdf}}`

- Include file name and page number for each matched line:

`pdfgrep --with-filename --page-number {{pattern}} {{file.pdf}}`

- Do a case-insensitive search for lines that begin with "foo" and return the first 3 matches:

`pdfgrep --max-count {{3}} --ignore-case {{'^foo'}} {{file.pdf}}`

- Find pattern in files with a `.pdf` extension in the current directory recursively:

`pdfgrep --recursive {{pattern}}`

- Find pattern on files that match a specific glob in the current directory recursively:

`pdfgrep --recursive --include {{'*book.pdf'}} {{pattern}}`

## 中文

> 在 PDF 文件中搜索文本。
> 更多信息：<https://pdfgrep.org>.

- 在 PDF 中查找与关键词匹配的行：

`pdfgrep {{关键词}} {{文件.pdf}}`

- 包含每个匹配行的文件名和页码：

`pdfgrep --with-filename --page-number {{关键词}} {{文件.pdf}}`

- 对以 "foo" 开头关键词搜索，返回前 3 个匹配项，不区分大小写：

`pdfgrep --max-count {{3}} --ignore-case {{'^foo'}} {{文件.pdf}}`

- 在当前目录中扩展名为.pdf 的文件中递归查找关键词：

`pdfgrep --recursive {{关键词}}`

- 在与当前目录中特定文件名 "*book.pdf" 匹配的文件上递归查找关键词：

`pdfgrep --recursive --include {{'*book.pdf'}} {{关键词}}`
