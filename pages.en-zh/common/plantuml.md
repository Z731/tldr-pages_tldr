# plantuml

## English introduction

> Create UML diagrams from a plain text language and render them in different formats.
> More information: <https://plantuml.com/en/command-line>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Render diagrams to default format (PNG):

`plantuml {{diagram1.puml}} {{diagram2.puml}}`

- EN (no matching Chinese example): Render a diagram in given format (e.g. `png`, `pdf`, `svg`, `txt`):

`plantuml -t {{format}} {{diagram.puml}}`

- EN (no matching Chinese example): Render all diagrams of a directory:

`plantuml {{path/to/diagrams}}`

- EN (no matching Chinese example): Render a diagram to the output directory:

`plantuml -o {{path/to/output}} {{diagram.puml}}`

- EN (no matching Chinese example): Render a diagram with the configuration file:

`plantuml -config {{config.cfg}} {{diagram.puml}}`

- EN (no matching Chinese example): Display help:

`plantuml -help`
