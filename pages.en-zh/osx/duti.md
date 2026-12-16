# duti

## English introduction

> Set default applications for document types and URL schemes on macOS.
> More information: <https://github.com/moretension/duti>.

## 中文介绍

> 在 macOS 上为文档类型和网页设置默认打开的应用程序。
> 更多信息：<https://github.com/moretension/duti>.

## Command examples

- EN: Set Safari as the default handler for HTML documents:

`duti -s {{com.apple.Safari}} {{public.html}} all`

- 中文：将 Safari 设置为 HTML 文档的默认打开程序：

`duti -s {{com.apple.Safari}} {{public.html}} all`

- EN: Set VLC as the default viewer for files with `.m4v` extensions:

`duti -s {{org.videolan.vlc}} {{m4v}} viewer`

- 中文：将 vlc 设置为扩展名为.m4v 的文件的默认查看器：

`duti -s {{org.videolan.vlc}} {{m4v}} viewer`

- EN: Set Finder as the default handler for the ftp:// URL scheme:

`duti -s {{com.apple.Finder}} "{{ftp}}"`

- 中文：将 Finder 设置为 ftp:// URL 访问的应用：

`duti -s {{com.apple.Finder}} {{ftp}}`

- EN: Display information about the default application for a given extension:

`duti -x {{ext}}`

- 中文：显示有关给定扩展名的默认应用程序的信息：

`duti -x {{ext}}`

- EN: Display the default handler for a given UTI:

`duti -d {{uti}}`

- 中文：显示给定的 UTI 对应默认的处理程序：

`duti -d {{uti}}`

- EN: Display all handlers of a given UTI:

`duti -l {{uti}}`

- 中文：显示给定 UTI 对应所有的处理程序：

`duti -l {{uti}}`
