# pr

## English introduction

> Paginate or columnate files for printing.
> More information: <https://www.gnu.org/software/coreutils/pr>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Print multiple files with a default header and footer:

`pr /etc/hosts /etc/services /etc/protocols`

- EN (no matching Chinese example): Print with a custom centered header:

`pr -h "Hosts and services" /etc/hosts /etc/services /etc/protocols`

- EN (no matching Chinese example): Print with numbered lines:

`pr -n /etc/hosts /etc/services /etc/protocols`

- EN (no matching Chinese example): Print all files together, one in each column, without a header or footer:

`pr -m -t /etc/hosts /etc/services /etc/protocols`

- EN (no matching Chinese example): Print, beginning at page 2, with a given page length (including header and footer):

`pr +2 -l 66 /etc/hosts /etc/services /etc/protocols`

- EN (no matching Chinese example): Print with an offset for each line and a truncating custom page width:

`pr -o 5 -w 80 /etc/hosts /etc/services /etc/protocols`
