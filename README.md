---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: e066e2c279c31e9848da59eaf3379606_bac3d84681c511f18a64525400826444
    ReservedCode1: DKrhDX97SbDPUDINXKdfw2ajsdRp9amRtokYFGt+Kw05l+d4l+/3+43Ej8eyi0tRftoygmd+Ns7FeCBuEpRnppEjQBQsk0ON7n2O7iRuDV/I/SEWBWkhAuNZgHddHcIsfJ+SAl5emkc02Q9yOpcu4kjIdQcV0eaZlYqLo8XBQ+u9oj7Ti1Fz+vIB/0k=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: e066e2c279c31e9848da59eaf3379606_bac3d84681c511f18a64525400826444
    ReservedCode2: DKrhDX97SbDPUDINXKdfw2ajsdRp9amRtokYFGt+Kw05l+d4l+/3+43Ej8eyi0tRftoygmd+Ns7FeCBuEpRnppEjQBQsk0ON7n2O7iRuDV/I/SEWBWkhAuNZgHddHcIsfJ+SAl5emkc02Q9yOpcu4kjIdQcV0eaZlYqLo8XBQ+u9oj7Ti1Fz+vIB/0k=
---

# DiffCraft

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.0-blue?style=flat-square" alt="version">
  <img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" alt="license">
  <img src="https://img.shields.io/badge/dependencies-0%20(zero)-brightgreen?style=flat-square" alt="dependencies">
</p>

<p align="center">
  <strong>精准的文本差异对比引擎 · 单文件 · 零依赖 · 即开即用</strong>
</p>

---

## 功能特性

| 特性 | 说明 |
|------|------|
| **双重对比粒度** | 行级 diff 快速定位变动区域；字符级 diff 精准标出行内每处修改 |
| **并排 / 统一视图** | 经典双栏对比，或类 GitHub PR 的统一视图，一键切换 |
| **多种输入方式** | 文本框粘贴、拖拽文件自动读取、输入 URL 远程抓取 |
| **实时防抖计算** | 输入即对比，300ms 防抖，万行级文本不卡顿 |
| **暗色 / 亮色模式** | 默认暗色主题，可切换亮色，自动记忆偏好 |
| **一键复制差异** | 将 diff 结果以统一格式复制到剪贴板 |
| **统计信息** | 实时展示新增 / 删除 / 未变行数统计 |
| **零依赖** | 单 HTML 文件，CDN 引入 jsdiff，无需构建工具 |

## 快速开始

### 方式一：直接打开

```bash
# 下载 index.html，双击在浏览器中打开
open index.html
```

### 方式二：本地服务器

```bash
# Python 3
python -m http.server 8080

# Node.js (需要安装 http-server)
npx http-server -p 8080

# 浏览器访问 http://localhost:8080
```

### 方式三：GitHub Pages

将 `index.html` 推送到仓库的 `gh-pages` 分支或 `docs/` 目录，在仓库 Settings → Pages 中启用即可。

## 使用指南

### 文本对比

1. 在左侧输入框粘贴**原始文本**，右侧粘贴**修改后文本**
2. 差异结果自动实时展示
3. 使用顶部工具栏切换视图和对比粒度

### 文件拖拽

支持的格式：`.txt` `.md` `.js` `.ts` `.py` `.json` `.html` `.css` `.xml` `.yaml` `.yml` `.log` `.csv` `.sh` `.bat` `.toml` `.ini` `.cfg`

直接将文件拖入输入框，自动读取并触发对比。

### URL 抓取

在输入框上方的 URL 栏填入远程文本地址，点击 **Fetch** 按钮即可拉取内容。

### 工具栏

| 按钮 | 功能 | 说明 |
|------|------|------|
| 统一 / 并排 | 视图切换 | 在统一视图和并排视图之间切换 |
| 行级 / 字符级 | 粒度切换 | 切换行级对比或行内字符级高亮 |
| 交换 | 左右互换 | 交换左右两侧文本内容 |
| 复制 | 复制差异 | 将 diff 结果复制到系统剪贴板 |
| 清除 | 清空内容 | 一键清空所有输入框和结果 |

## 技术栈

- **diff 引擎**：[jsdiff](https://github.com/kpdecker/jsdiff) v5.x（CDN 引入）
- **字体**：Space Grotesk + JetBrains Mono（Google Fonts）
- **部署**：纯静态 HTML，无构建步骤

## 浏览器兼容性

| 浏览器 | 最低版本 |
|--------|----------|
| Chrome | 90+ |
| Firefox | 90+ |
| Safari | 15+ |
| Edge | 90+ |

## 项目结构

```
.
├── index.html          # 完整应用（单文件）
└── README.md           # 项目文档
```

## License

MIT © 2026 DiffCraft
*（内容由AI生成，仅供参考）*
