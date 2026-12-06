# MoneyLens v1 (Python / Flet 原型版)

> [!TIP]
> **这是 MoneyLens 的第一代 Python + Flet 原型仓库。**
> 后续已全面重构升级为更轻量、支持真图表交互与离线本地存储的第二代版本：**[MoneyLens v2 (PWA & Android App)](https://github.com/yang79726/moneylens2)**（获 **2026 年中国大学生计算机设计大赛省级一等奖**）。
>
> 🔗 **在线直接体验 v2 正式版**：[https://yang79726.github.io/moneylens2/](https://yang79726.github.io/moneylens2/)

---

## 📌 项目定位与演进说明

**MoneyLens v1** 是个人财务智能分析工具的初代探索版本，基于 **Python + [Flet](https://flet.dev/) (0.21.2) + Pandas + OpenPyXL** 构建，旨在实现不依赖云端服务器、本地解析微信与支付宝账单的跨端财务分析界面。

在完成初代原型验证后，为解决 Flet 打包 Android APK 体积与构建链路限制、并引入 ECharts 交互式图表与浏览器端持久化能力，项目演进为纯前端零依赖架构的 **[`moneylens2`](https://github.com/yang79726/moneylens2)**（PWA + 原生 Android WebView 打包）。本仓库作为初代 Python 技术原型予以保留。

---

## ✨ 核心功能 (v1 实现)

- **跨平台账单导入与多编码适配**（`data_processor.py`）
  - 支持 **支付宝 `.csv`**（自动识别 `gbk` / `utf-8-sig` / `utf-8` / `gb18030` 编码与表头定位）及 **微信支付 `.xlsx` / `.csv`** 账单解析。
  - 基于交易时间、交易对方与金额自动去重。
- **两级消费智能分类与隐私脱敏**
  - 内置覆盖交通出行、网购消费、餐饮美食、休闲娱乐、生活服务、教育培训、医疗健康等 7 大类关键词分类引擎。
  - 支持「隐私脱敏模式」开关，展示时自动遮罩交易对方敏感名称。
- **多维度月度 / 总计 KPI 与消费画像**（`converters.py`）
  - 自动切分月度视图与总计视图，计算总支出、日均支出、恩格尔系数及深夜（22:00–04:00）消费占比。
  - 自动判定消费画像标签（如「食堂战神」「深夜购物狂」「精致利己」「稳健派」）。
- **“生理性”生存成本换算与猫咪理财官**（`LifeCostConverter`）
  - 将支出金额换算为等效搬砖工时（按 ¥20/小时）与大米重量（按 ¥2.6/斤）及可维持口粮天数，提供直观消费感知。
- **多层级可视化视图**（`charts.py`）
  - 提供旭日图风格多级穿透展开列表、资金流向（平台 → 分类）列表、大额支出排行（> ¥100）、月度趋势条及商家消费 TOP 榜，支持深/浅色主题切换。

---

## 📁 文件结构

```text
moneylens/
├── main.py               # Flet 应用入口与交互界面
├── data_processor.py     # 支付宝/微信账单解析、去重、分类与 KPI 引擎
├── converters.py         # 月度 KPI 提取与 LifeCostConverter 生存成本换算模块
├── charts.py             # 层级展开、资金流向、大额支出与趋势排行 UI 组件
├── requirements.txt      # Python 依赖 (flet==0.21.2, pandas, openpyxl)
└── logo.png              # 应用图标
```

---

## 🚀 本地运行方式

### 环境要求
- Python 3.10+

### 安装与启动

```bash
git clone https://github.com/yang79726/moneylens.git
cd moneylens
pip install -r requirements.txt
python main.py
```

---

## 📄 开源协议

本项目基于 [MIT License](./LICENSE) 开源。
