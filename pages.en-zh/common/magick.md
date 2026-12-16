# magick

## English introduction

> Create, edit, compose, or convert bitmap images.
> ImageMagick version 7+. See `convert` for versions 6 and below.
> More information: <https://imagemagick.org/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Convert file type:

`magick {{image.png}} {{image.jpg}}`

- EN (no matching Chinese example): Resize an image, making a new copy:

`magick convert -resize {{100x100}} {{image.jpg}} {{image.jpg}}`

- EN (no matching Chinese example): Create a GIF using images:

`magick {{*.jpg}} {{images.gif}}`

- EN (no matching Chinese example): Create checkerboard pattern:

`magick -size {{640x480}} pattern:checkerboard {{checkerboard.png}}`

- EN (no matching Chinese example): Convert images to individual PDF pages:

`magick {{*.jpg}} +adjoin {{page-%d.pdf}}`
