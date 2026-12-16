# chafa

## English introduction

> Image printing in the terminal.
> See also: `catimg`, `pixterm`.
> More information: <https://hpjansson.org/chafa>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Render an image directly in the terminal:

`chafa {{path/to/file}}`

- EN (no matching Chinese example): Render an image with 24-bit [c]olor:

`chafa -c full {{path/to/file}}`

- EN (no matching Chinese example): Improve image rendering with small color palettes using dithering:

`chafa -c 16 --dither ordered {{path/to/file}}`

- EN (no matching Chinese example): Render an image, making it appear pixelated:

`chafa --symbols vhalf {{path/to/file}}`

- EN (no matching Chinese example): Render a monochrome image with only braille characters:

`chafa -c none --symbols braille {{path/to/file}}`
