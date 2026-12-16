# tesseract

## English introduction

> OCR (Optical Character Recognition) engine.
> More information: <https://github.com/tesseract-ocr/tesseract>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Recognize text in an image and save it to `output.txt` (the `.txt` extension is added automatically):

`tesseract {{image.png}} {{output}}`

- EN (no matching Chinese example): Specify a custom language (default is English) with an ISO 639-2 code (e.g. deu = Deutsch = German):

`tesseract -l deu {{image.png}} {{output}}`

- EN (no matching Chinese example): List the ISO 639-2 codes of available languages:

`tesseract --list-langs`

- EN (no matching Chinese example): Specify a custom page segmentation mode (default is 3):

`tesseract -psm {{0_to_10}} {{image.png}} {{output}}`

- EN (no matching Chinese example): List page segmentation modes and their descriptions:

`tesseract --help-psm`
