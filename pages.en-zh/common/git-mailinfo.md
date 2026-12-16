# git mailinfo

## English introduction

> Extract patch and authorship information from a single email message.
> More information: <https://git-scm.com/docs/git-mailinfo>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Extract the patch and author data from an email message:

`git mailinfo {{message|patch}}`

- EN (no matching Chinese example): Extract but remove leading and trailing whitespace:

`git mailinfo -k {{message|patch}}`

- EN (no matching Chinese example): Remove everything from the body before a scissors line (e.g. "-->* --") and retrieve the message or patch:

`git mailinfo --scissors {{message|patch}}`
