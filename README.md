# oxipng for TerraMaster TOS

在终端运行 oxipng，对 PNG 图片进行无损压缩。上游开发者为 Joshua Holmer，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载适合设备架构的 Deb 和 `SHA256SUMS`，核对摘要后在应用中心手动安装。 [TOS 包发布](https://github.com/LuYifei-TOS-CLI/tos-oxipng/releases)

```sh
oxipng -o 2 --out optimized.png input.png
```

示例将优化结果写到单独的文件，适合在归档图片前比较大小。

## 来源

安装包使用已校验的官方 Linux 可执行文件，并随包分发上游许可证。 [官方 Release](https://github.com/oxipng/oxipng/releases/tag/v10.2.1) · [对应版本源码](https://github.com/oxipng/oxipng/tree/v10.2.1)
