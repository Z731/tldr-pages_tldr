# git mergetool

## English introduction

> Run merge conflict resolution tools to resolve merge conflicts.
> More information: <https://git-scm.com/docs/git-mergetool>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Launch the default merge tool to resolve conflicts:

`git mergetool`

- EN (no matching Chinese example): List valid merge tools:

`git mergetool --tool-help`

- EN (no matching Chinese example): Launch the merge tool identified by a name:

`git mergetool --tool {{tool_name}}`

- EN (no matching Chinese example): Don't prompt before each invocation of the merge tool:

`git mergetool --no-prompt`

- EN (no matching Chinese example): Explicitly use the GUI merge tool (see the `merge.guitool` config variable):

`git mergetool --gui`

- EN (no matching Chinese example): Explicitly use the regular merge tool (see the `merge.tool` config variable):

`git mergetool --no-gui`
