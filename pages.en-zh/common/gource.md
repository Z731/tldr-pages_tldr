# gource

## English introduction

> Renders an animated tree diagram of Git, SVN, Mercurial and Bazaar repositories.
> It shows files and directories being created, modified or removed over time.
> More information: <https://gource.io>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run gource in a directory (if it isn't the repository's root directory, the root is sought up from there):

`gource {{path/to/repository}}`

- EN (no matching Chinese example): Run gource in the current directory, with a custom output resolution:

`gource -{{width}}x{{height}}`

- EN (no matching Chinese example): Set a custom timescale for the animation:

`gource -c {{time_scale_multiplier}}`

- EN (no matching Chinese example): Set how long each day should be in the animation (this combines with -c, if provided):

`gource -s {{seconds}}`

- EN (no matching Chinese example): Set fullscreen mode and a custom background color:

`gource -f -b {{hex_color_code}}`

- EN (no matching Chinese example): Set a title for the animation:

`gource --title {{title}}`
