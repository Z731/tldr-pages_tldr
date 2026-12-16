# hostnamectl

## English introduction

> Get or set the hostname of the computer.
> More information: <https://manned.org/hostnamectl>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Get the hostname of the computer:

`hostnamectl`

- EN (no matching Chinese example): Set the hostname of the computer:

`sudo hostnamectl set-hostname "{{hostname}}"`

- EN (no matching Chinese example): Set a pretty hostname for the computer:

`sudo hostnamectl set-hostname --static "{{hostname.example.com}}" && sudo hostnamectl set-hostname --pretty "{{hostname}}"`

- EN (no matching Chinese example): Reset hostname to its default value:

`sudo hostnamectl set-hostname --pretty ""`
