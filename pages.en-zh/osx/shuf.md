# shuf

## English introduction

> Generate random permutations.
> More information: <https://www.unix.com/man-page/linux/1/shuf/>.

## 中文介绍

> 生成随机排列。
> 更多信息：<https://www.unix.com/man-page/linux/1/shuf/>.

## Command examples

- EN: Randomize the order of lines in a file and output the result:

`shuf {{filename}}`

- 中文：随机化文件中的行顺序并输出结果：

`shuf {{文件名}}`

- 中文（无匹配英文示例）：只输出结果的前 5 条：

`shuf -n {{5}} {{文件名}}`

- 中文（无匹配英文示例）：将结果输出写入另一个文件：

`shuf {{文件名}} -o {{输出_文件名}}`

- EN: Only output the first 5 entries of the result:

`shuf --head-count={{5}} {{filename}}`

- 中文：生成范围（1-10）内的随机数：

`shuf -i {{1-10}}`

- EN (no matching Chinese example): Write output to another file:

`shuf {{filename}} --output={{output_filename}}`

- EN (no matching Chinese example): Generate random numbers in range 1-10:

`shuf --input-range={{1-10}}`
