# kosmorro

## English introduction

> Compute the ephemerides and the events for a given date, at a given position on Earth.
> More information: <https://kosmorro.space>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Get ephemerides for Paris, France:

`kosmorro --latitude={{48.7996}} --longitude={{2.3511}}`

- EN (no matching Chinese example): Get ephemerides for Paris, France, in the UTC+2 timezone:

`kosmorro --latitude={{48.7996}} --longitude={{2.3511}} --timezone={{2}}`

- EN (no matching Chinese example): Get ephemerides for Paris, France, on June 9th, 2020:

`kosmorro --latitude={{48.7996}} --longitude={{2.3511}} --date={{2020-06-09}}`

- EN (no matching Chinese example): Generate a PDF (note: TeXLive must be installed):

`kosmorro --format={{pdf}} --output={{path/to/file.pdf}}`
