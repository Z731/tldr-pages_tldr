# feh

## English

> Lightweight image viewing utility.
> More information: <https://feh.finalrewind.org>.

- View images locally or using a URL:

`feh {{path/to/images}}`

- View images recursively:

`feh --recursive {{path/to/images}}`

- View images without window borders:

`feh --borderless {{path/to/images}}`

- Exit after the last image:

`feh --cycle-once {{path/to/images}}`

- Set the slideshow cycle delay:

`feh --slideshow-delay {{seconds}} {{path/to/images}}`

- Set your wallpaper (centered, filled, maximized, scaled or tiled):

`feh --bg-{{center|fill|max|scale|tile}} {{path/to/image}}`

- Create a montage of all images within a directory. Outputs as a new image:

`feh --montage --thumb-height {{150}} --thumb-width {{150}} --index-info "{{%nn%wx%h}}" --output {{path/to/montage_image.png}}`

## 中文

> 轻量级图像查看工具。
> 更多信息：<https://feh.finalrewind.org>.

- 查看本地图像或使用 URL：

`feh {{图片路径}}`

- 递归查看图像：

`feh --recursive {{图片路径}}`

- 使用无边框窗口查看图像：

`feh --borderless {{图片路径}}`

- 在浏览完最后一个图像之后退出：

`feh --cycle-once {{图片路径}}`

- 设置幻灯片放映周期延迟时间（秒）：

`feh --slideshow-delay {{秒}} {{图片路径}}`

- 设置墙纸（居中、填充、最大化、缩放或平铺）：

`feh --bg-{{center|fill|max|scale|tile}} {{图片路径}}`
