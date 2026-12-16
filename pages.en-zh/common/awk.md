# awk

## English introduction

> A versatile programming language for working on files.
> More information: <https://github.com/onetrueawk/awk>.

## 中文介绍

> 一种用于文件处理的通用编程语言。
> 更多信息：<https://github.com/onetrueawk/awk>.

## Command examples

- EN: Print the fifth column (a.k.a. field) in a space-separated file:

`awk '{print $5}' {{path/to/file}}`

- 中文：以空格为分隔符，打印文件每行第五列（也称作字段）：

`awk '{print $5}' {{文件名}}`

- EN: Print the second column of the lines containing "foo" in a space-separated file:

`awk '/{{foo}}/ {print $2}' {{path/to/file}}`

- 中文：以空格为分隔符，打印文件包含“foo” 的所有行的第二列：

`awk '/{{foo}}/ {print $2}' {{文件名}}`

- EN: Print the last column of each line in a file, using a comma (instead of space) as a field separator:

`awk -F ',' '{print $NF}' {{path/to/file}}`

- 中文：以逗号而不是空格作为分隔符，打印文件每行的最后一列：

`awk -F ',' '{print $NF}' {{文件名}}`

- EN: Sum the values in the first column of a file and print the total:

`awk '{s+=$1} END {print s}' {{path/to/file}}`

- 中文：计算文件的第一列数值之和并打印：

`awk '{s+=$1} END {print s}' {{文件名}}`

- EN: Print every third line starting from the first line:

`awk 'NR%3==1' {{path/to/file}}`

- 中文：从第一行开始，每三行打印一行：

`awk 'NR%3==1' {{文件名}}`

- EN: Print different values based on conditions:

`awk '{if ($1 == "foo") print "Exact match foo"; else if ($1 ~ "bar") print "Partial match bar"; else print "Baz"}' {{path/to/file}}`

- 中文：根据条件不同，打印不同内容：

`awk '{if ($1 == "foo") print "Exact match foo"; else if ($1 ~ "bar") print "Partial match bar"; else print "Baz"}' {{文件名}}`

- EN: Print all lines where the 10th column value equals the specified value:

`awk '($10 == value)'`

- 中文：打印第 10 列等于指定值的所有行：

`awk '($10 == 指定值)'`

- EN: Print all the lines which the 10th column value is between a min and a max:

`awk '($10 >= min_value && $10 <= max_value)'`

- 中文：打印第 10 列介于最小值和最大值之间的所有行：

`awk '($10 >= 最小值 && $10 <= 最大值)'`
