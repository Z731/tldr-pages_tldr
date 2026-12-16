# webpack

## English introduction

> Bundle a web project's js files and other assets into a single output file.
> More information: <https://webpack.js.org>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a single output file from an entry point file:

`webpack {{app.js}} {{bundle.js}}`

- EN (no matching Chinese example): Load CSS files too from the JavaScript file (this uses the CSS loader for `.css` files):

`webpack {{app.js}} {{bundle.js}} --module-bind '{{css=css}}'`

- EN (no matching Chinese example): Pass a config file (with e.g. the entry script and the output filename) and show compilation progress:

`webpack --config {{webpack.config.js}} --progress`

- EN (no matching Chinese example): Automatically recompile on changes to project files:

`webpack --watch {{app.js}} {{bundle.js}}`
