# netselect-apt

## English introduction

> Create a `sources.list` file for a Debian mirror with the lowest latency.
> More information: <https://manpages.debian.org/latest/netselect-apt/netselect-apt.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create `sources.list` using the lowest latency server:

`sudo netselect-apt`

- EN (no matching Chinese example): Specify Debian branch, stable is used by default:

`sudo netselect-apt {{testing}}`

- EN (no matching Chinese example): Include non-free section:

`sudo netselect-apt --non-free`

- EN (no matching Chinese example): Specify a country for the mirror list lookup:

`sudo netselect-apt -c {{India}}`
