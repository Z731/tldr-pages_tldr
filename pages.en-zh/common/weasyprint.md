# weasyprint

## English introduction

> Render HTML to PDF or PNG.
> More information: <https://weasyprint.org/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Render an HTML file to PDF:

`weasyprint {{path/to/input.html}} {{path/to/output}}.pdf`

- EN (no matching Chinese example): Render an HTML file to PNG, including an additional user stylesheet:

`weasyprint {{path/to/input.html}} {{path/to/output}}.png --stylesheet {{path/to/stylesheet.css}}`

- EN (no matching Chinese example): Output additional debugging information when rendering:

`weasyprint {{path/to/input.html}} {{path/to/output}}.pdf --verbose`

- EN (no matching Chinese example): Specify a custom resolution when outputting to PNG:

`weasyprint {{path/to/input.html}} {{path/to/output}}.png --resolution {{300}}`

- EN (no matching Chinese example): Specify a base URL for relative URLs in the input HTML file:

`weasyprint {{path/to/input.html}} {{path/to/output}}.png --base-url {{url_or_filename}}`
