# import

## English introduction

> Capture some or all of an X server screen, and save the image to a file.
> Part of the ImageMagick library.
> More information: <https://imagemagick.org/script/import.php>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Capture the entire X server screen in the PostScript image format:

`import -window root {{output.postscript}}`

- EN (no matching Chinese example): Capture contents of a remote X server screen in the PNG format:

`import -window root -display {{remote_host}}:{{screen}}.{{display}} {{output.png}}`

- EN (no matching Chinese example): Capture a specific window, given its ID as displayed by `xwininfo`, into the JPEG format:

`import -window {{window_id}} {{output.jpg}}`
