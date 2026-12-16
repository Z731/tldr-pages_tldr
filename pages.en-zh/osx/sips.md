# sips

## English introduction

> Apple Scriptable Image Processing System.
> Raster/Query images and ColorSync ICC Profiles.
> More information: <https://ss64.com/osx/sips.html>.

## 中文介绍

> 苹果的处理文件脚本系统。
> 光栅 / 查询图像 和 颜色同步 ICC 配置文件。
> 更多信息：<https://ss64.com/osx/sips.html>.

## Command examples

- EN: Specify an output directory so that originals do not get modified:

`sips --out {{path/to/out_dir}}`

- 中文：S 指定一个输出目录，这样原始文件就不会被修改：

`sips --out {{目标 / 文件夹 / 输出文件夹}}`

- EN: Resample image at specified size, Image aspect ratio may be altered:

`sips --resampleHeightWidth {{1920}} {{300}} {{image.ext}}`

- 中文：以指定的大小对图像重新采样，图像纵横比可能会更改：

`sips -z {{1920}} {{300}} {{图片文件。扩展名}}`

- EN: Resample image so height and width aren't greater than specified size (notice the capital Z):

`sips --resampleHeightWidthMax {{1920}} {{300}} {{image.ext}}`

- 中文：对图像重新取样，使高度和宽度不大于指定的大小（注意大写 Z）：

`sips -Z {{1920}} {{300}} {{图片文件。扩展名}}`

- EN: Resample all images in a directory to fit a width of 960px (honoring aspect ratio):

`sips --resampleWidth {{960}} {{path/to/images}}`

- 中文：对目录中的所有图像重新取样，以适应 960px 的宽度（保持纵横比）：

`sips --resampleWidth {{960}} {{目标 / 文件夹 / 所有图片文件}}`

- EN: Convert an image from CMYK to RGB:

`sips --matchTo "/System/Library/ColorSync/Profiles/Generic RGB Profile.icc" {{path/to/image.ext}} {{path/to/out_dir}}`

- 中文：将图像从 CMYK 转换为 RGB：

`sips --matchTo '/System/Library/ColorSync/Profiles/Generic RGB Profile.icc' {{目标 / 文件夹 / 图片。扩展}} {{目标 / 文件夹 / 输出文件夹}}`

- EN: Remove ColorSync ICC profile from an image:

`sips --deleteProperty profile --deleteColorManagementProperties {{path/to/image.ext}}`

- 中文：从图像中删除 ColorSync ICC 配置：

`sips -d profile --deleteColorManagementProperties {{目标 / 文件夹 / 图片。扩展}}`
