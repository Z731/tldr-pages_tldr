# pv

## English introduction

> Monitor the progress of data through a pipe.
> More information: <https://manned.org/pv>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Print the contents of the file and display a progress bar:

`pv {{path/to/file}}`

- EN (no matching Chinese example): Measure the speed and amount of data flow between pipes (`--size` is optional):

`command1 | pv --size {{expected_amount_of_data_for_eta}} | command2`

- EN (no matching Chinese example): Filter a file, see both progress and amount of output data:

`pv -cN in {{big_text_file}} | grep {{pattern}} | pv -cN out > {{filtered_file}}`

- EN (no matching Chinese example): Attach to an already running process and see its file reading progress:

`pv -d {{PID}}`

- EN (no matching Chinese example): Read an erroneous file, skip errors as `dd conv=sync,noerror` would:

`pv -EE {{path/to/faulty_media}} > image.img`

- EN (no matching Chinese example): Stop reading after reading specified amount of data, rate limit to 1K/s:

`pv -L 1K --stop-at --size {{maximum_file_size_to_be_read}}`
