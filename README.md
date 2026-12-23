<div align="center">

<img src="assets/logo.svg" width="96" height="96" alt="Hajimi-chan Theme Logo" />

# Hajimi-chan Theme for Google Antigravity

**纯官方协议 · 零侵入 · 高对比护眼的「哈基米娘（Gemini 娘）」深色主题插件**

[简体中文](README.md) · [English](README.en.md)

</div>

---

## 视觉预览

### 新建对话 / Home 首页（16:9 宽屏插画 + 柔和底边渐变融合）
![Hajimi-chan Home Preview](docs/preview-home.png)

### 三栏工作台 / 对话窗口（居中防裁切全身立绘 + 零暗斑高可读排版）
![Hajimi-chan 3-Pane Preview](docs/preview-3pane.png)

---

## 核心特性

- **纯官方原生主题协议，零侵入零风险**：仅由 `plugin.json` + `themes/*.json` + `assets/` 组成，不注入脚本、不修改客户端文件、不依赖 CDP 补丁，跨 **Windows / macOS / Linux** 原生生效且随客户端安全升级。
- **正宗社区「哈基米娘」视觉锚点**：还原薰衣草紫 → 玫粉渐变波浪长发、双侧小丸子发髻、蓬松猫耳与上翘猫尾、**左粉玫红 × 右金黄异色瞳**、叠放三颗四芒星发卡、小虎牙俏皮神态与星空偶像短裙，首页与对话区同脸同画风。
- **单栏 & 三栏自适应居中防裁切**：
  - `wallpapers.chat`：轻量全铺暗紫星云动态 SVG（遵循 `prefers-reduced-motion` 系统减弱动效）；
  - `wallpapers.chatColumn`：零暗斑透明 RGBA 居中全身立绘 SVG（`preserveAspectRatio="xMidYMid meet"`），在窄三栏分屏与宽单栏窗口下均保持居中、头脚完整、靴底悬停在输入框安全区上方。
- **实测 WCAG AA/AAA 护眼对比度**：
  - 三栏阶梯色阶：左侧栏 `#110E20` → 主画布 `#151226` → 卡片/输入框 `#221D3B`，主色 `#E08CFF` 搭配粉金异瞳语法高亮；
  - 纯底正文对比度 **`16.63:1`**，壁纸最亮像素处最低正文对比度 **`6.81:1`**（远高于 WCAG AA `4.5:1` 标准）；
  - 主按钮对比度 **`8.51:1`**，全部 18 项 Prism 代码语法高亮最低对比度 **`6.16:1`**。
- **双预设开箱即用**：
  - **`Hajimi-chan`**（Dark）：完整体验（首页 16:9 插画 + 对话星云 + 居中全身立绘）。
  - **`Hajimi-chan Minimal`**（Dark）：同源暗紫粉金三栏配色与语法高亮，关闭壁纸，适合录屏、演示与极致专注。

---

## 安装方式

### 方式一：通过 Antigravity CLI 一键安装（推荐）

```bash
agy plugin install https://github.com/todm0830/antigravity-hajimi-theme
```

### 方式二：Git Clone 直接安装（桌面端通用）

**Windows（PowerShell）：**

```powershell
git clone https://github.com/todm0830/antigravity-hajimi-theme.git "$env:USERPROFILE\.gemini\config\plugins\antigravity-hajimi-theme"
```

**macOS / Linux：**

```bash
git clone https://github.com/todm0830/antigravity-hajimi-theme.git ~/.gemini/config/plugins/antigravity-hajimi-theme
```

### 方式三：手动下载 ZIP

1. 在本仓库点击 **Code → Download ZIP**（或前往 **Releases** 下载压缩包）；
2. 解压并将包含 `plugin.json` 的文件夹放到 Antigravity 全局插件目录：
   - Windows：`%USERPROFILE%\.gemini\config\plugins\antigravity-hajimi-theme\`
   - macOS / Linux：`~/.gemini/config/plugins/antigravity-hajimi-theme/`

---

## 启用与切换

1. 打开 Google Antigravity（若客户端界面尚未刷新出新目录，重启或刷新界面一次即可）；
2. 前往左侧 **插件（Plugins） → 已安装（Installed） → Hajimi-chan Theme**，在 **Themes** 卡片中点击 **`Hajimi-chan`**（或 **`Hajimi-chan Minimal`**）旁的 **Apply**；
3. 也可以随时在 **设置（Settings） → 外观（Appearance） → 预设（Preset）** 中一键切换或恢复为 `Default`。

---

## 目录结构

```text
antigravity-hajimi-theme/
├── plugin.json                         # 官方插件清单
├── themes/
│   ├── hajimi-chan-dark.json           # Hajimi-chan 完整深色主题
│   └── hajimi-chan-minimal-dark.json   # Hajimi-chan Minimal 无壁纸深色主题
├── assets/
│   ├── logo.svg                        # 哈基米娘异瞳四芒星插件图标
│   ├── home-hajimi-dark.webp           # 首页 16:9 插画（106 KB）
│   ├── chat-hajimi-dark.svg            # 对话区全铺星云动态 SVG（3.5 KB）
│   └── chat-col-hajimi-dark.svg        # 对话区居中防裁切全身立绘 SVG（135 KB）
├── docs/                               # README 预览图
├── LICENSE                             # MIT（配置与代码）
└── ASSETS-LICENSE.md                   # CC BY-NC-SA 4.0（美术资产与非官方声明）
```

---

## 许可协议与非官方免责声明

- **代码与主题配置（JSON / SVG 布局壳 / 文档）**：基于 [MIT License](LICENSE) 开源。
- **角色壁纸美术资产**：基于 [CC BY-NC-SA 4.0](ASSETS-LICENSE.md) 共享（署名 · 非商业性使用 · 相同方式共享），插画为针对深色 UI 阅读专门生成的 AI 辅助原创素材，仅供非商业同人交流，禁止商用倒卖。
- **非官方同人声明**：本项目为独立开源的社区非官方同人主题插件，角色灵感致敬中文互联网开源/二次元社区广泛流传的「Gemini 娘 / 哈基米娘」拟人文化，与 Google LLC、Google DeepMind 或 Google Antigravity 官方无任何隶属、背书或合作关系。
