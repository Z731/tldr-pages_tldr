# argon2

## English introduction

> Calculate Argon2 cryptographic hashes.
> More information: <https://github.com/P-H-C/phc-winner-argon2#command-line-utility>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Calculate a hash with a password and a salt with the default parameters:

`echo "{{password}}" | argon2 "{{salt_text}}"`

- EN (no matching Chinese example): Calculate a hash with the specified algorithm:

`echo "{{password}}" | argon2 "{{salt_text}}" -{{d|i|id}}`

- EN (no matching Chinese example): Display the output hash without additional information:

`echo "{{password}}" | argon2 "{{salt_text}}" -e`

- EN (no matching Chinese example): Calculate a hash with given iteration [t]imes, [m]emory usage, and [p]arallelism parameters:

`echo "{{password}}" | argon2 "{{salt_text}}" -t {{5}} -m {{20}} -p {{7}}`
