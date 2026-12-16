# p7zip

## English introduction

> Wrapper of 7-Zip file archiver with high compression ratio.
> Internally executes either 7za or 7zr command.
> More information: <https://p7zip.sourceforge.net>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Archive a file, replacing it with a 7zipped compressed version:

`p7zip {{path/to/file}}`

- EN (no matching Chinese example): Archive a file keeping the input file:

`p7zip -k {{path/to/file}}`

- EN (no matching Chinese example): Decompress a file, replacing it with the original uncompressed version:

`p7zip -d {{compressed.ext}}.7z`

- EN (no matching Chinese example): Decompress a file keeping the input file:

`p7zip -d -k {{compressed.ext}}.7z`

- EN (no matching Chinese example): Skip some checks and force compression or decompression:

`p7zip -f {{path/to/file}}`
