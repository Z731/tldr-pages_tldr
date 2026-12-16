# bmaptool

## English

> Create or copy block maps intelligently (designed to be faster than `cp` or `dd`).
> More information: <https://source.tizen.org/documentation/reference/bmaptool>.

- Create a blockmap from image file:

`bmaptool create -o {{blockmap.bmap}} {{source.img}}`

- Copy an image file into sdb:

`bmaptool copy --bmap {{blockmap.bmap}} {{source.img}} {{/dev/sdb}}`

- Copy a compressed image file into sdb:

`bmaptool copy --bmap {{blockmap.bmap}} {{source.img.gz}} {{/dev/sdb}}`

- Copy an image file into sdb without using a blockmap:

`bmaptool copy --nobmap {{source.img}} {{/dev/sdb}}`

## 中文

> 便捷地创建或复制块文件映射（被设计的比`cp`或`dd`更快）。
> 更多信息：<https://source.tizen.org/documentation/reference/bmaptool>.

- 使用图片生成块图文件：

`bmaptool create -o {{blockmap 格式文件.bmap}} {{图片文件}}`

- 复制图片到指定目录：

`bmaptool copy --bmap {{blockmap 格式文件}} {{图片文件}} {{/开发路径/sdb}}`

- 复制压缩后的图片到指定目录：

`bmaptool copy --bmap {{blockmap 格式文件}} {{图片文件.gz}} {{/开发路径/sdb}}`

- 复制图片的时候，不将图片转成块图：

`bmaptool copy --nobmap {{图片文件}} {{/开发路径/sdb}}`
