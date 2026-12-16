# gcalcli

## English introduction

> Command-line tool to interact with Google Calendar.
> Requests Google API authorization upon first launch.
> More information: <https://github.com/insanum/gcalcli>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List your events for all your calendars over the next 7 days:

`gcalcli agenda`

- EN (no matching Chinese example): Show events starting from or between specific dates (also takes relative dates e.g. "tomorrow"):

`gcalcli agenda {{mm/dd}} [{{mm/dd}}]`

- EN (no matching Chinese example): List events from a specific calendar:

`gcalcli --calendar {{calendar_name}} agenda`

- EN (no matching Chinese example): Display an ASCII calendar of events by week:

`gcalcli calw`

- EN (no matching Chinese example): Display an ASCII calendar of events for a month:

`gcalcli calm`

- EN (no matching Chinese example): Quick-add an event to your calendar:

`gcalcli --calendar {{calendar_name}} quick "{{mm/dd}} {{HH:MM}} {{event_name}}"`

- EN (no matching Chinese example): Add an event to calendar. Triggers interactive prompt:

`gcalcli --calendar "{{calendar_name}}" add`
