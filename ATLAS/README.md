# ATLAS Global — Region Type Series

地理字标系列 / v2.0

<img src="Other/Preview-Core.png" width="1000" alt="ATLAS 核心六款预览">
<img src="Other/Preview-Expansion.png" width="1000" alt="ATLAS 全球扩展精选">

ATLAS 是适用于 Egern 等支持远程 PNG 的客户端的地区字标图标库。暖白色基底、深墨色字标与经过简化和重新构图的旗帜几何元素组成统一的视觉系统。

## 覆盖与兼容

249/249 个 ISO 3166-1 alpha-2 正式分配的地区代码（国家、地区和属地），另有 EU（欧盟）、UN（联合国）、XK（科索沃，非 ISO 扩展）以及 UK 兼容文件。GB 是英国的 ISO 正式代码；为保持 v1/Qure 使用习惯，GB.png 与 UK.png 完全相同，图标内显示 UK。合计 253 个文件名、252 款独立设计，253 个 PNG 与 253 个 SVG。v2 新增 181 款；v1 的 72 个 PNG 和 72 个 SVG 全部逐字节保留。

26 个经 Qure Color 订阅清单确认的地区缩写与旧版兼容。**推荐部署在独立 ATLAS 目录，切勿直接覆盖 Qure 全库。** ATLAS 中 AI=安圭拉、CC=科科斯群岛、LA=老挝；与 Qure 同名非地区资源可能冲突。全名国旗、功能、地图类图标不在本项目范围。

## 在 Egern 中使用

将整个项目根目录上传至 GitHub 公开仓库内的 `ATLAS/` 目录。替换下方的 OWNER、REPO、BRANCH 为实际值：

```yaml
icon: https://raw.githubusercontent.com/OWNER/REPO/BRANCH/ATLAS/IconSet/Color/HK.png
```

按地区代码更换文件名，例如 TW.png、JP.png、SG.png、UK.png、US.png。若项目直接部署于独立仓库根目录，则移除 URL 中的 `ATLAS/`。部署后先确认 Raw URL 返回 HTTP 200 和 PNG 图片。更新现有链接后，如果客户端仍显示旧缓存，可使用不同的版本目录或带提交 SHA 的 Raw 链接。

## 浏览与维护

[全量预览](Other/Preview-All.png) · [新增精选](Other/Preview-Expansion.png) · [浅色 24/32 px](Other/QA-Light-32-24.png) · [深色 24/32 px](Other/QA-Dark-32-24.png)

[交互式预览](preview.html)（将 ZIP 解压后直接用浏览器打开，可离线搜索与调整尺寸） · [完整 CSV 清单](Other/coverage.csv) · [JSON manifest](Other/manifest.json) · [Qure 兼容映射](Other/qure-letter-map.json) · [校验结果](Other/validation.json)

`IconSet/Color/`：256 × 256 RGBA PNG。`IconSet/SVG/`：可编辑 SVG（字体轮廓路径，无外部资源）。`Other/motifs-v2.json`：新增图标的几何构图与参考类型。`Other/SHA256SUMS.txt`：全部图标的 SHA-256 校验值。SVG 为维护时的主文件；修改后可按 256 × 256 重新渲染 PNG。

## 视觉规范与特别地区

画布 256 px，8 px 透明边距、240 px 图标色块、30 px 圆角、暖白 #F3F0E8、深墨 #20252A、最大字标宽 206 px、上部字标区域与底部 76 px 图形区域；无渐变、无阴影。Inter Display ExtraBold 转轮廓，无需在设备上安装字体。

旗帜元素为独立绘制的简化艺术构图，允许缩减星数、徽章细节及旗帜比例，服务于小尺寸地区识别。不是标准旗帜文件或政治地位声明。没有统一正式旗帜的属地采用所属地区配色或地理特征，例如 BQ、AQ、HM、UM、BV、SJ。AF 采用历史三色配色，因现行旗帜国际地位存在争议；SY 采用 2025 年宪法宣言所定绿白黑与三颗红星；IO 保留 ISO 代码及对应传统旗帜参考。当地非正式旗帜、行政旗帜与其他特殊选择在 manifest 的 reference_type 中记录。并非每个地区的旗帜法律地位都经过逐一官方核查。

## 参考与来源

- ISO 3166 官方说明：https://www.iso.org/iso-3166-country-codes.html
- 地区代码集合：pycountry，ISO 3166-1 数据，生成时 249 个代码；与 https://flagicons.lipis.dev/ 所列 ISO 集合数量交叉核对。
- 旗帜参考：https://flagicons.lipis.dev/ ；https://commons.wikimedia.org/wiki/Dependent_territory_flags
- Qure 兼容命名来源：https://raw.githubusercontent.com/Koolson/Qure/master/Other/QureColor.json
- 叙利亚旗帜参考：https://en.wikisource.org/wiki/File:Flag_of_Syria.svg
- Inter 字体：Rasmus Andersson 与贡献者，SIL Open Font License 1.1，https://rsms.me/inter/ 。本项目不分发字体文件。

ATLAS 采用独立绘制的图案，不复制 Qure 原始 PNG 或 SVG。感谢 Koolson/Qure 提供的地区大字图标使用场景与命名灵感。

## 校验状态

249 个 ISO 代码全部存在，PNG/SVG 对应、尺寸、透明背景、矢量路径、自包含 SVG、v1 字节一致性以及新 SVG/PNG 像素一致性均通过自动校验。已生成并检查全量浅色/深色 24/32 px 联系表。未在 Egern 真机环境中测试。
