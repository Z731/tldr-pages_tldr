# copyq

## English introduction

> Clipboard manager with advanced features.
> More information: <https://hluk.github.io/CopyQ/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Launch CopyQ to store clipboard history:

`copyq`

- EN (no matching Chinese example): Show current clipboard content:

`copyq clipboard`

- EN (no matching Chinese example): Insert raw text into the clipboard history:

`copyq add -- {{text1}} {{text2}} {{text3}}`

- EN (no matching Chinese example): Insert text containing escape sequences ('\n', '\t') into the clipboard history:

`copyq add {{firstline\nsecondline}}`

- EN (no matching Chinese example): Print the content of the first 3 items in the clipboard history:

`copyq read 0 1 2`

- EN (no matching Chinese example): Copy a file's contents into the clipboard:

`copyq copy < {{file.txt}}`

- EN (no matching Chinese example): Copy a JPEG image into the clipboard:

`copyq copy image/jpeg < {{image.jpg}}`
