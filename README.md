# 街头识车 · Car Class

> 在街上看到一辆车，马上查它的**车标、品牌、车型和价格** —— 手机端专用。

![mobile](https://img.shields.io/badge/手机端-适配-blue) ![data](https://img.shields.io/badge/数据-2026--09-red) ![license](https://img.shields.io/badge/license-MIT-green)

## 这是什么

一个纯前端、手机友好的 H5 页面（单文件 HTML + 静态资源）。当你走在街上看到一辆不认识的车：

1. 打开页面，按**车标**在网格中找品牌（或直接搜索品牌/车型名）
2. 点进品牌，查看**品牌定位、在售热门车型、指导价区间**
3. 每个车型带**价格刻度条**，0-100 万刻度上一眼看出这车大概什么价位

## 功能

- **车标大全**：41 个常见汽车品牌，覆盖豪华 / 合资 / 国产 / 新势力
- **双维筛选**：按品牌类型（豪华/合资/国产/新势力）+ 车身形态（轿车/SUV/MPV/微型车）
- **即时搜索**：支持品牌中文名、品牌英文 id、车型名（如：汉兰达 / su7 / byd）
- **价格可视化**：每条车型指导价 + 0-100 万刻度条
- **纯前端零依赖**：无框架、无构建、无后端，打开即用，可离线缓存

## 使用

```bash
# 方式一：本地直接打开
将项目下载/克隆到本地，用浏览器打开 index.html 即可

# 方式二：GitHub Pages（推荐，手机随时访问）
仓库 Settings → Pages → Deploy from a branch → 选 main / (root)
访问 https://<用户名>.github.io/car_class/
```

## 项目结构

```
car_class/
├── index.html          # 单页应用（数据 + 样式 + 逻辑内联）
├── assets/
│   └── logos/          # 41 个品牌车标图片（PNG / SVG）
└── README.md
```

## 数据说明

- 车型与**指导价区间**采集自各品牌官网及主流汽车媒体（汽车之家 / 太平洋汽车 / 易车 / 车主之家），更新至 **2026 年 9 月**。
- 价格为**厂商指导价**，不含终端优惠，实际成交价以当地经销商为准。
- 价格前带「约」的条目为估算值，尚未逐条复核。
- 车标图片来自 [filippofilip95/car-logos-dataset](https://github.com/filippofilip95/car-logos-dataset)（MIT 协议，logo 版权归各品牌所有）及 Wikimedia Commons。
- 覆盖 41 个品牌、约 130 款热门车型；更多品牌和车型持续补充中。

## 免责声明

本项目仅供学习与日常参考，价格信息具有时效性，购车决策请以官方渠道信息为准。

## License

MIT
