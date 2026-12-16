# icalBuddy

## English introduction

> Command-line utility for printing events and tasks from the macOS calendar database.
> More information: <https://hasseg.org/icalBuddy/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show events later today:

`icalBuddy --includeOnlyEventsFromNowOn eventsToday`

- EN (no matching Chinese example): Show uncompleted tasks:

`icalBuddy uncompletedTasks`

- EN (no matching Chinese example): Show a formatted list separated by calendar for all events today:

`icalBuddy --formatOutput --separateByCalendar eventsToday`

- EN (no matching Chinese example): Show tasks for a specified number of days:

`icalBuddy --includeOnlyEventsFromNowOn "tasksDueBefore:today+{{days}}"`

- EN (no matching Chinese example): Show events in a time range:

`icalBuddy eventsFrom:{{start_date}} to:{{end_date}}`
