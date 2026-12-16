# pdfseparate

## English introduction

> Portable Document Format (PDF) file page extractor.
> More information: <https://manpages.debian.org/unstable/poppler-utils/pdfseparate.1.en.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Extract pages from PDF file and make a separate PDF file for each page:

`pdfseparate {{path/to/source_filename.pdf}} {{path/to/destination_filename-%d.pdf}}`

- EN (no matching Chinese example): Specify the first/start page for extraction:

`pdfseparate -f {{3}} {{path/to/source_filename.pdf}} {{path/to/destination_filename-%d.pdf}}`

- EN (no matching Chinese example): Specify the last page for extraction:

`pdfseparate -l {{10}} {{path/to/source_filename.pdf}} {{path/to/destination_filename-%d.pdf}}`
