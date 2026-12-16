# steghide

## English introduction

> Steganography tool for JPEG, BMP, WAV and AU file formats.
> More information: <https://github.com/StefanoDeVuono/steghide>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Embed data in a PNG, prompting for a passphrase:

`steghide embed --coverfile {{path/to/image.png}} --embedfile {{path/to/data.txt}}`

- EN (no matching Chinese example): Extract data from a WAV audio file:

`steghide extract --stegofile {{path/to/sound.wav}}`

- EN (no matching Chinese example): Display file information, trying to detect an embedded file:

`steghide info {{path/to/file.jpg}}`

- EN (no matching Chinese example): Embed data in a JPEG image, using maximum compression:

`steghide embed --coverfile {{path/to/image.jpg}} --embedfile {{path/to/data.txt}} --compress {{9}}`

- EN (no matching Chinese example): Get the list of supported encryption algorithms and modes:

`steghide encinfo`

- EN (no matching Chinese example): Embed encrypted data in a JPEG image, e.g. with Blowfish in CBC mode:

`steghide embed --coverfile {{path/to/image.jpg}} --embedfile {{path/to/data.txt}} --encryption {{blowfish|...}} {{cbc|...}}`
