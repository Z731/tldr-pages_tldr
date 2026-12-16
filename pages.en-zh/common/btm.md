# btm

## English

> An alternative to `top`.
> Aims to be lightweight, cross-platform and more graphical than `top`.
> More information: <https://github.com/ClementTsang/bottom>.

- Show the default layout (CPU, memory, temperatures, disk, network, and processes):

`btm`

- Enable basic mode, removing charts and condensing data (similar to `top`):

`btm --basic`

- Use big dots instead of small ones in charts:

`btm --dot_marker`

- Show also battery charge and health status:

`btm --battery`

- Refresh every 250 milliseconds and show the last 30 seconds in the charts:

`btm --rate 250 --default_time_value 30000`

## 中文

> 命令行`top`的替代品。
> 比 `top` 更轻便，支持跨平台、图表更丰富。
> 更多信息：<https://github.com/ClementTsang/bottom>.

- 展示默认布局（cpu, 内存，温度，磁盘，网络和 进程）：

`btm`

- 开启基础模式，关闭图表和高亮（接近于 `top`）：

`btm --basic`

- 将图表中的小点换成大点：

`btm --dot_marker`

- 展示电池充电和健康状态：

`btm --battery`

- 设置图表刷新间隔和留存数据的时长：

`btm --rate 250 --default_time_value 30000`
