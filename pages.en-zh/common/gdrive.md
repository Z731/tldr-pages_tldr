# gdrive

## English introduction

> Command-line tool to interact with Google Drive.
> Folder/file ID can be obtained from the Google Drive folder or ID URL.
> More information: <https://github.com/gdrive-org/gdrive>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Upload a local path to the parent folder with the specified ID:

`gdrive upload -p {{id}} {{path/to/file_or_folder}}`

- EN (no matching Chinese example): Download file or directory by ID to current directory:

`gdrive download {{id}}`

- EN (no matching Chinese example): Download to a given local path by its ID:

`gdrive download --path {{path/to/folder}} {{id}}`

- EN (no matching Chinese example): Create a new revision of an ID using a given file or folder:

`gdrive update {{id}} {{path/to/file_or_folder}}`
