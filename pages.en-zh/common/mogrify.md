# mogrify

## English introduction

> Perform operations on multiple images, such as resizing, cropping, flipping, and adding effects.
> Changes are applied directly to the original file.
> More information: <https://imagemagick.org/script/mogrify.php>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Resize all JPEG images in the directory to 50% of their initial size:

`mogrify -resize {{50%}} {{*.jpg}}`

- EN (no matching Chinese example): Resize all images starting with "DSC" to 800x600:

`mogrify -resize {{800x600}} {{DSC*}}`

- EN (no matching Chinese example): Convert all PNGs in the directory to JPEG:

`mogrify -format {{jpg}} {{*.png}}`

- EN (no matching Chinese example): Halve the saturation of all image files in the current directory:

`mogrify -modulate {{100,50}} {{*}}`

- EN (no matching Chinese example): Double the brightness of all image files in the current directory:

`mogrify -modulate {{200}} {{*}}`
