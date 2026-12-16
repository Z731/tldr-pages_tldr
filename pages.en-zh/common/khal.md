# khal

## English introduction

> A text-based calendar and scheduling application for the command-line.
> More information: <https://lostpackets.de/khal>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start khal on interactive mode:

`ikhal`

- EN (no matching Chinese example): Print all events scheduled in personal calendar for the next seven days:

`khal list -a {{personal}} {{today}} {{7d}}`

- EN (no matching Chinese example): Print all events scheduled not in personal calendar for tomorrow at 10:00:

`khal at -d {{personal}} {{tomorrow}} {{10:00}}`

- EN (no matching Chinese example): Print a calendar with a list of events for the next three months:

`khal calendar`

- EN (no matching Chinese example): Add new event to personal calendar:

`khal new -a {{personal}} {{2020-09-08}} {{18:00}} {{18:30}} "{{Dentist appointment}}"`
