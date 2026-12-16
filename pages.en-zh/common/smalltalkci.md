# smalltalkci

## English introduction

> Framework for testing Smalltalk projects with GitHub Actions, Travis CI, AppVeyor, GitLab CI, and others.
> More information: <https://github.com/hpi-swa/smalltalkCI>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run tests for a configuration file:

`smalltalkci {{path/to/.smalltalk.ston}}`

- EN (no matching Chinese example): Run tests for the `.smalltalk.ston` configuration in the current directory:

`smalltalkci`

- EN (no matching Chinese example): Debug tests in headful mode (show VM window):

`smalltalkci --headful`

- EN (no matching Chinese example): Download and prepare a well-known smalltalk image for the tests:

`smalltalkci --smalltalk {{Squeak64-Trunk}}`

- EN (no matching Chinese example): Specify a custom Smalltalk image and VM:

`smalltalkci --image {{path/to/Smalltalk.image}} --vm {{path/to/vm}}`

- EN (no matching Chinese example): Clean up caches and delete builds:

`smalltalkci --clean`
