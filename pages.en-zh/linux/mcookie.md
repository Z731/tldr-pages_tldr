# mcookie

## English introduction

> Generates random 128-bit hexadecimal numbers.
> More information: <https://manned.org/mcookie>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Generate a random number:

`mcookie`

- EN (no matching Chinese example): Generate a random number, using the contents of a file as a seed for the randomness:

`mcookie --file {{path/to/file}}`

- EN (no matching Chinese example): Generate a random number, using a specific number of bytes from a file as a seed for the randomness:

`mcookie --file {{path/to/file}} --max-size {{number_of_bytes}}`

- EN (no matching Chinese example): Print the details of the randomness used, such as the origin and seed for each source:

`mcookie --verbose`
