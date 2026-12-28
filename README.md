# 实时高清缩略图（Eagle 插件）

让 Eagle 平铺视图中的静态图片缩略图在滚动时以原图清晰度实时显示，滚出视野后恢复原生缩略图。

> 完全免费、无偿共享。第三方社区插件，非 Eagle 官方出品。

## 功能特性

- 滚动实时高清：只对进入视野的缩略图加载原图，滚出后恢复。
- 自由开关：插件窗口一键开启 / 关闭。
- 零额外磁盘占用：直接引用本地原图，不复制缩略图副本。
- 只处理静态图片：支持 `jpg / jpeg / png / webp / bmp / tiff / tif`。
- 不处理 GIF 和视频文件。
- 不修改原图，不持久化改写资源库缩略图数据。

## 安装

1. 下载本仓库 ZIP，或直接克隆：
   ```bash
   git clone https://github.com/OkitsuneYoO/eagle-live-fullres-thumb.git
