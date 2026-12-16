# quarto

## English introduction

> An open-source scientific and technical publishing system built on Pandoc.
> More information: <https://quarto.org/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a new project:

`quarto create-project {{path/to/destination_directory}} --type {{book|default|website}}`

- EN (no matching Chinese example): Create a new blog website:

`quarto create-project {{path/to/destination_directory}} --type {{website}} --template {{blog}}`

- EN (no matching Chinese example): Render input file(s) to different formats:

`quarto render {{path/to/file.{{qmd|rmd|ipynb}}}} --to {{html|pdf|docx}}`

- EN (no matching Chinese example): Render and preview a document or a website:

`quarto preview {{path/to/destination_directory|path/to/file}}`

- EN (no matching Chinese example): Publish a document or project to Quarto Pub, Github Pages, RStudio Connect or Netlify:

`quarto publish {{quarto-pub|gh-pages|connect|netlify}}`
