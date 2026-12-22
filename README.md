# KOBE 回放播放器地形资源（kobe-assets-4）

KOBE 回放播放器使用的地形文件，由 GitHub Pages 发布，播放器按分段（Range）读取。每个文件的地址、字节数和 SHA-256 见播放器仓库的 `assets/manifest.json`。

## 资源文件

| 文件 | 内容 | 来源 |
| --- | --- | --- |
| `iraq.kvt.gz` | 地图 iraq 的高程和卫星底图 | 由 DCS World 游戏文件转换 |
| `kola.kvt.00.gz` 至 `kola.kvt.01.gz` | 地图 kola 的高程和卫星底图，分 2 卷 | 由 DCS World 游戏文件转换 |
| `marianas_wwii.kvt.gz` | 地图 marianas_wwii 的高程和卫星底图 | 由 DCS World 游戏文件转换 |
| `mariana_islands.kvt.gz` | 地图 mariana_islands 的高程和卫星底图 | 由 DCS World 游戏文件转换 |
| `nevada.kvt.gz` | 地图 nevada 的高程和卫星底图 | 由 DCS World 游戏文件转换 |
| `persian_gulf.kvt.00.gz` 至 `persian_gulf.kvt.01.gz` | 地图 persian_gulf 的高程和卫星底图，分 2 卷 | 由 DCS World 游戏文件转换 |
| `sinai.kvt.00.gz` 至 `sinai.kvt.01.gz` | 地图 sinai 的高程和卫星底图，分 2 卷 | 由 DCS World 游戏文件转换 |
| `syria.kvt.00.gz` 至 `syria.kvt.01.gz` | 地图 syria 的高程和卫星底图，分 2 卷 | 由 DCS World 游戏文件转换 |
| `the_channel.kvt.gz` | 地图 the_channel 的高程和卫星底图 | 由 DCS World 游戏文件转换 |

`.gz` 结尾的文件**不是 gzip 压缩文件**，内容是原始的 KVT1 地形字节，不要解压。使用 `.gz` 扩展名，是为了让 GitHub Pages 按原始字节发送，并正确响应分段（Range）请求。分卷文件按卷号顺序拼接起来，就是完整的 KVT1 文件。

## 数据来源和权利声明

- War Thunder 及其模型和地图数据归 Gaijin Entertainment 所有。
- DCS World 及其地形数据归 Eagle Dynamics SA 所有。
- ACMI 是 Tacview（Raia Software）的文件格式。
- 本项目是非官方的玩家项目，与上述公司没有关联，也没有得到它们的认可或授权。
- 权利人如要求移除相关文件，请在本仓库提交 issue。

## English summary

Terrain files of the KOBE replay viewer, served by GitHub Pages and read with HTTP range requests. The data were converted from War Thunder (Gaijin Entertainment) and DCS World (Eagle Dynamics SA) game files; all rights remain with their owners. This is an unofficial fan project, not affiliated with or endorsed by Gaijin Entertainment, Eagle Dynamics or Raia Software (Tacview). Rights holders can request removal by opening an issue. The `.gz` files hold raw KVT1 terrain bytes, not gzip data; volumes concatenated in order give the complete file.
