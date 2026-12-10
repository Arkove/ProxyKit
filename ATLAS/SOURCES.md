# 资料来源与设计说明 / Sources & Design Notes

ATLAS 是独立绘制的地区字标系列。下列资料用于确定地区代码覆盖、旗帜参考、命名兼容以及字体使用，并不表示这些项目是 ATLAS 的作者。

## 地区代码与命名

[ISO 3166](https://www.iso.org/iso-3166-country-codes.html) 是地区代码的规范依据。本项目以 pycountry 提供的 ISO 3166-1 数据建立 249 个正式分配的 alpha-2 代码清单，并与 [flag-icons](https://flagicons.lipis.dev/) 的地区集合交叉核对。EU、UN、XK 为额外支持的代码；UK 为兼容文件名，GB 为英国的正式 ISO 代码。

[Qure Color 订阅清单](https://raw.githubusercontent.com/Koolson/Qure/master/Other/QureColor.json) 用于核对 26 个已有地区字标文件名。ATLAS 不复制 Qure 的原始 PNG 或 SVG 图标，文件名兼容不表示项目隶属关系。[兼容映射](Other/qure-letter-map.json) 记录对应关系；AI、CC、LA 等文件名在不同图标库中可能具有不同用途。

## 旗帜与地域图形

旗帜参考资料包括 [flag-icons](https://flagicons.lipis.dev/) 和 [Wikimedia Commons：属地旗帜](https://commons.wikimedia.org/wiki/Dependent_territory_flags)。[叙利亚旗帜参考](https://en.wikisource.org/wiki/File:Flag_of_Syria.svg) 用于相应地区的旗帜构图核对。几何元素采用独立绘制和重新构图的方式实现，并根据小尺寸显示需求简化星数、比例及徽章细节。

对没有统一正式旗帜的属地，采用所属地区配色或当地代表性符号。部分特殊地区的设计选择包括：AF 采用历史黑红绿三色配色；SY 采用 2025 年宪法宣言所定绿白黑与三颗红星；IO 采用传统旗帜参考。完整设计依据见 [manifest.json](Other/manifest.json) 的 `reference_type` 字段与 [motifs-v2.json](Other/motifs-v2.json)。这些图标服务于地域识别，部分旗帜的法律地位尚未逐一进行官方核查。

## 字体

字标使用 [Inter](https://rsms.me/inter/)（Rasmus Andersson 与贡献者），依据 [SIL Open Font License 1.1](https://openfontlicense.org/) 使用。项目中的 SVG 字形为绘制后的轮廓路径，不随项目分发字体文件。有关字体用于图形作品的说明，见 [OFL FAQ 1.1](https://openfontlicense.org/ofl-faq/)。

## 设计与维护资料

暖白色底面、深墨色字标、统一画布与经过简化的旗帜几何构图属于 ATLAS 的设计体系。PNG 与 SVG 的文件校验记录见 [validation.json](Other/validation.json) 和 [SHA256SUMS.txt](Other/SHA256SUMS.txt)。
