# pytest

## English introduction

> Run Python tests.
> More information: <https://docs.pytest.org/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run tests from specific files:

`pytest {{path/to/test_file1.py path/to/test_file2.py ...}}`

- EN (no matching Chinese example): Run tests with names matching a specific [k]eyword expression:

`pytest -k {{expression}}`

- EN (no matching Chinese example): Exit as soon as a test fails or encounters an error:

`pytest --exitfirst`

- EN (no matching Chinese example): Run tests matching or excluding markers:

`pytest -m {{marker_name1 and not marker_name2}}`

- EN (no matching Chinese example): Run until a test failure, continuing from the last failing test:

`pytest --stepwise`

- EN (no matching Chinese example): Run tests without capturing output:

`pytest --capture=no`
