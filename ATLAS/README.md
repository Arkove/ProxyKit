<h1 align="center">A T L A S</h1>
<p align="center"><strong>Global Region Type Series</strong></p>
<p align="center">Typography meets geography.<br>以字标识别地域，以几何重构旗帜。</p>
<p align="center"><code>v2.0</code> · <code>249 ISO regions</code> · <code>PNG + SVG</code> · <a href="LICENSE.md"><code>CC BY-NC 4.0</code></a></p>

<p align="center">
  <img src="Other/Preview-Core.png" width="960" alt="ATLAS 地区图标及浅色、深色小尺寸显示预览">
</p>

<p align="center">
  <a href="Other/Preview-All.png">全量图标预览</a> ·
  <a href="Other/coverage.csv">地区覆盖清单</a> ·
  <a href="Other/manifest.json">JSON 索引</a>
</p>

## About / 关于 ATLAS

ATLAS 是一套面向网络工具与代理客户端的地区字标图标。设计以大字号字母、暖白色底面与旗帜几何元素为基础，将地域特征融入统一的视觉系统。每款图标都以清晰的地区代码为主要识别信息，并通过色彩和几何构图体现地域差异。

适用于 Egern 及其他支持自定义远程 PNG 图标的客户端。

## Collection / 图标系列

| 覆盖范围 | 规格 |
| --- | --- |
| ISO 3166-1 alpha-2 | 249 / 249 |
| 扩展代码 | EU、UN、XK |
| 兼容文件名 | UK（GB 的兼容别名） |
| 独立设计 | 252 款 |
| 文件数量 | 253 PNG + 253 SVG |
| PNG | 256 × 256 px，透明背景 |
| SVG | 自包含矢量路径，无外部字体依赖 |

<p align="center">
  <img src="Other/Preview-Expansion.png" width="960" alt="ATLAS 全球地区扩展图标精选">
</p>

[查看全部 253 个图标文件名的预览](Other/Preview-All.png) · [浅色模式 24/32 px](Other/QA-Light-32-24.png) · [深色模式 24/32 px](Other/QA-Dark-32-24.png)

## Usage / 使用方法

在 Egern 的策略组图标设置中填入相应的 PNG 远程地址；也可以在 YAML 配置中设置 `icon` 字段。

```yaml
icon: https://raw.githubusercontent.com/Arkove/ProxyKit/main/ATLAS/IconSet/Color/HK.png
```

以上为本项目在公开仓库 `ATLAS/` 目录中的实际地址，按地区代码更换文件名即可。若项目位于仓库根目录，则删除 URL 中的 `ATLAS/`。

| 地区 | 文件 |
| --- | --- |
| 香港 | [HK.png](IconSet/Color/HK.png) |
| 台湾 | [TW.png](IconSet/Color/TW.png) |
| 日本 | [JP.png](IconSet/Color/JP.png) |
| 新加坡 | [SG.png](IconSet/Color/SG.png) |
| 英国 | [UK.png](IconSet/Color/UK.png) / [GB.png](IconSet/Color/GB.png) |
| 美国 | [US.png](IconSet/Color/US.png) |

其他地区按两位字母代码选择文件。`GB` 是英国的 ISO 正式代码，GB 与 UK 文件内容相同，图标内统一显示 UK。

将项目下载并解压后，打开 [preview.html](preview.html) 可离线搜索地区、调整预览尺寸、切换深浅色模式及下载单个图标。

## Design / 设计体系

字标负责识别，旗帜元素提供地域特征。全系列采用 Inter Display ExtraBold 字形、暖白 `#F3F0E8` 与深墨 `#20252A`，结合统一的 256 px 画布、30 px 圆角、透明边距及底部几何构图。所有图形采用平面化表达，无渐变或阴影；文字在 SVG 中已转为路径。

旗帜元素经过艺术化简化与重新构图，部分属地采用所属地区配色或当地代表性符号。具体设计选择见 [资料来源与设计说明](SOURCES.md)。

## Files / 项目结构

```text
IconSet/
  Color/        256 px PNG
  SVG/          矢量源文件
Other/          预览、地区索引、兼容映射及校验记录
preview.html    离线交互预览
README.md       项目说明
SOURCES.md      资料来源与设计说明
LICENSE.md      非商业许可与商业授权说明
```

如需替换其他图标库中的地区字标，建议将 ATLAS 放在独立目录中，避免同名文件覆盖原有功能图标。兼容命名见 [地区映射](Other/qure-letter-map.json)。

## Maintenance / 维护

当前版本 v2.0，已通过 ISO 代码覆盖、PNG/SVG 文件对应、图像尺寸、透明边距及矢量文件结构检查，并生成 24/32 px 深浅色预览。详细结果见 [校验报告](Other/validation.json) 和 [SHA-256 校验清单](Other/SHA256SUMS.txt)。Egern 真机显示效果仍待验证。

如发现地区代码错误、几何图形不准确或小尺寸识别问题，欢迎[提交 Issue](https://github.com/Arkove/ProxyKit/issues/new)，并附上地区代码及相关截图。

## License / 使用许可

ATLAS 图标采用 [Creative Commons Attribution-NonCommercial 4.0 International（CC BY-NC 4.0）](https://creativecommons.org/licenses/by-nc/4.0/) 许可，在项目权利人有权授权的范围内，允许免费进行非商业使用、分享和修改。公开分享时须注明 ATLAS 项目及来源，链接至许可证，并注明是否修改。个人在代理客户端中使用图标无需付费，即使客户端本身为付费软件。

商业使用须事先取得项目权利人的单独书面授权并支付约定的许可费用。商业软件集成、付费订阅服务、商业素材包及其他以商业利益或金钱报酬为主要目的的使用，不包含在公开许可中。

如需商业授权，请通过[本仓库 Issue](https://github.com/Arkove/ProxyKit/issues)联系项目维护者，说明使用场景、产品名称、分发方式及授权范围。具体费用与条款另行协商。

The ATLAS icon artwork is available under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Commercial use requires a separate paid license and prior written permission from the rights holder. For commercial licensing enquiries, please contact the project maintainer via [GitHub Issues](https://github.com/Arkove/ProxyKit/issues).

完整授权范围见 [LICENSE.md](LICENSE.md)。
