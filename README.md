# Vibe Design Tips Skill (Community All-in-One Collection)

> **⚠️ 版权声明与原作者致谢 / Attribution & Credits**  
> 本仓库为社区整理的 **All-in-One 合集 Skill 封装版本（非官方仓库）**。  
> 全部设计规范、量化参数与分期改造提示词均源自设计师 **枯白 Kubai（[@Kubai087](https://x.com/Kubai087)）** 的开源免费系列教程 [**《999 个小技巧，让你 Vibe 的产品更有质感》**](https://vibedesign.tips/)（原站：[`https://vibedesign.tips`](https://vibedesign.tips/) · 原帖推荐：[X 讨论帖](https://x.com/Kubai087/status/2122917792903209141)）。  
> 原作者官方在网站按**单篇分散形式**提供逐期独立 `SKILL.md` 安装（截至 2026-11-19 官方 GitHub 发布的主仓库是动态图标库 [`kubai087/kubai-icons`](https://github.com/kubai087/kubai-icons)）。为了方便 AI Coding Agent 在一次对话中综合检索与应用全套规范，本仓库将已发布的 **001～036 期** 规范浓缩为统一入口 `SKILL.md` + 36 篇分册索引 `issues/`，供个人学习与开发辅助使用。**所有原始设计教程与提示词的著作权及解释权归原作者 [@Kubai087](https://x.com/Kubai087) 所有。**

---

## ✨ 这个合集 Skill 有什么不同？

- **一页总览 + 按需深入**：`SKILL.md` 提炼了高频通用的设计法则（同心圆角、微拟物按钮、等宽数字排版、浮层与加载状态矩阵、选择控件矩阵、液态玻璃边缘光与动效曲线），并兼顾 **Web CSS** 与 **iOS/macOS SwiftUI** 双端实现；
- **全 36 期完整收录**：`issues/001-*.md` ～ `issues/036-*.md` 原样收录了官网提供的完整分期改造规则与量化参数，Agent 可在需要某一项专项打磨（如镭射卡 `#018`、滚动卡片 `#019`、选择控件诊断 `#020`）时按需读取对应分册；
- **多端 Agent 开箱即用**：兼容 **Claude Code**、**OpenAI Codex CLI**、**Antigravity**、**Cursor** 等支持 `SKILL.md` 规范的工具。

---

## 🚀 一键安装 / Quick Install

```bash
git clone https://github.com/iamvicliu/vibe-design-tips-skill.git
cd vibe-design-tips-skill
chmod +x install.sh
./install.sh
```

`install.sh` 会自动将本 Skill（含 `SKILL.md` 与 `issues/`）安装到以下本机存在的 Agent 技能目录（也可传入参数指定单个目录）：

- Claude Code: `~/.claude/skills/vibe-design-tips`
- Codex: `~/.codex/skills/vibe-design-tips`
- Antigravity / Gemini: `~/.gemini/config/skills/vibe-design-tips`

### 手动安装 / Manual Install

只需将本仓库的 `SKILL.md` 和 `issues/` 文件夹整体拷贝到你所用 AI 工具的全局或项目级 `skills/vibe-design-tips/` 目录即可，例如：

```bash
mkdir -p ~/.claude/skills/vibe-design-tips
cp -R SKILL.md issues ~/.claude/skills/vibe-design-tips/
```

---

## ⚡ 本地自动同步更新（3 种方式） / Local Auto-Update

云端仓库每天会自动从官网同步新增与修订期数。为了让本地已安装的 Skill 自动跟进最新版本，可按常用工具选择以下任一方式：

### 1. 跨工具全自动同步（推荐，覆盖 Claude Code / Codex / Antigravity）

使用 `--link` 软链接安装并开启本地后台定时拉取（macOS 自动注册 `launchd`，Linux 自动配置 `cron`，默认每 4 小时 + 开机检测一次）：

```bash
# 软链接安装 + 开启后台自动更新（推荐）
./install.sh --link --enable-auto-update

# 若需要拷贝实文件（例如需跨设备同步），也可直接开启定时复制更新
./install.sh --enable-auto-update --interval 6

# 先预览将写入的后台任务配置而不真正修改系统
./install.sh --link --enable-auto-update --dry-run

# 关闭并移除本地定时更新任务
./install.sh --disable-auto-update
```

> 说明：后台脚本 `scripts/auto_sync.sh` 仅在拉取到新提交时才刷新文件，遇到断网或本地有未提交改动时会自动保留现有版本；拷贝模式下通过 `rsync --delete` 同步，不会残留已删除的旧分期文件。

### 2. Claude Code 原生插件市场自动更新

本仓库已内置 `.claude-plugin/marketplace.json` 与 `plugin.json`，每次云端同步新内容时 GitHub Actions 会自动递增插件版本号，支持 Claude Code 原生检测与自动更新：

```text
# 一步安装（Claude Code 2.1.275+）
/plugin install vibe-design-tips --marketplace iamvicliu/vibe-design-tips-skill

# 或分步添加市场并安装
/plugin marketplace add iamvicliu/vibe-design-tips-skill
/plugin install vibe-design-tips@vibe-design-tips
```

安装后在 `/plugin` → **Marketplaces** 中为 `vibe-design-tips` 开启 **Auto-update**，即可在每次启动 Claude Code 会话时自动检查并更新插件缓存。

### 3. `npx skills` CLI 统一管理

如果平时使用 Vercel Labs `skills` CLI 管理多端 Skill，也可直接安装并在需要时一条命令更新：

```bash
npx skills add iamvicliu/vibe-design-tips-skill
npx skills update
```

---

## 🔄 自动同步官网更新 / Auto Sync

本仓库通过 GitHub Actions（[`.github/workflows/sync-official.yml`](./.github/workflows/sync-official.yml)）**每天定时**从官方站点 [`https://vibedesign.tips`](https://vibedesign.tips/) 抓取最新发布及修订的分期内容，自动更新 `issues/`、`SKILL.md` 与 `README.md` 并提交到主分支（也支持在 Actions 页面手动点击 **Run workflow** 立即触发）。

本地手动同步与更新安装：

```bash
# 从官网同步最新期数与修订内容（纯 Python 3 标准库，无需安装依赖）
python3 scripts/sync_official.py

# 仅预览变更不写入文件
python3 scripts/sync_official.py --dry-run

# 同步官网最新内容并重新安装到本地 Agent 目录
./install.sh --sync
```

---

## 📚 收录期数一览（001～036 期）

<!-- AUTO-SYNC:README-TABLE:START -->
| 期数 | 主题 | 分册文件 |
| :--- | :--- | :--- |
| `#001` | 有按压反馈的拟物按钮（五层级、五层材质、按压光影） | [`001-skeuomorphic-buttons.md`](./issues/001-skeuomorphic-buttons.md) |
| `#002` | 级联菜单安全三角区与延时规则 | [`002-cascade-menu.md`](./issues/002-cascade-menu.md) |
| `#003` | 实时 ASCII 字符画与有序抖色（Dither） | [`003-ascii-dither.md`](./issues/003-ascii-dither.md) |
| `#004` | 同心圆角公式（`r = R - p`）与连续曲率（Squircle / Superellipse） | [`004-continuous-corners.md`](./issues/004-continuous-corners.md) |
| `#005` | 拖拽排序光标、落点线与相邻避让动效 | [`005-drag-ripple.md`](./issues/005-drag-ripple.md) |
| `#006` | 悬停立体翻书卡片 | [`006-book-cards.md`](./issues/006-book-cards.md) |
| `#007` | 中英文排版与等宽数字防抖动（`tabular-nums` / `text-wrap`） | [`007-type-switches.md`](./issues/007-type-switches.md) |
| `#008` | Wiki 与帮助中心双栏大纲布局规范 | [`008-wiki-layout.md`](./issues/008-wiki-layout.md) |
| `#009` | 浮层分级规则（Tooltip / Popover / Popconfirm / Drawer / Dialog） | [`009-overlays.md`](./issues/009-overlays.md) |
| `#010` | 液态玻璃六层材质与自适应文字对比度 | [`010-liquid-glass.md`](./issues/010-liquid-glass.md) |
| `#011` | 缓动曲线与动效 Token 体系 | [`011-easing-curves.md`](./issues/011-easing-curves.md) |
| `#012` | AI 对话消息气泡六种材质与收发/展开动效 | [`012-message-bubbles.md`](./issues/012-message-bubbles.md) |
| `#013` | 冲击波光环与透镜色散特效 | [`013-shockwave-glow.md`](./issues/013-shockwave-glow.md) |
| `#014` | 卡片删除消散特效（Burn / Plume / Blocks / Peel） | [`014-card-delete.md`](./issues/014-card-delete.md) |
| `#015` | 界面连续性与跨状态共享元素过渡 | [`015-ui-continuity.md`](./issues/015-ui-continuity.md) |
| `#016` | Toast 与通知中心的选择、堆叠与自动消隐规则 | [`016-toast-or-notification.md`](./issues/016-toast-or-notification.md) |
| `#017` | 加载状态选择矩阵（300ms 门槛 / 原地旋转 / 骨架屏 / 乐观更新） | [`017-loading-states.md`](./issues/017-loading-states.md) |
| `#018` | 3D 视差镭射卡片（6 种箔片材质预设与正反翻转） | [`018-holo-card.md`](./issues/018-holo-card.md) |
| `#019` | 滚动驱动的 5 种长页卡片交互（堆叠 / 飞牌 / 画廊 / 封面流 / 图片展开） | [`019-scroll-cards.md`](./issues/019-scroll-cards.md) |
| `#020` | 开关、复选框、单选、分段选择与下拉控件选用规则 | [`020-choice-controls.md`](./issues/020-choice-controls.md) |
| `#021` | 景深环形卡片、边缘玻璃色散与流体渐变（环内/环外双视角） | [`021-ring-cards.md`](./issues/021-ring-cards.md) |
| `#022` | 空状态诊断与改造（线框版 / 图标版 / 迷你版、按钮与文案规范） | [`022-empty-states.md`](./issues/022-empty-states.md) |
| `#023` | 以本站实践为例，系统处理手机端 PWA 安装、去掉 iOS 点击高亮、底部滚动折叠 Tab 与 Safari 顶底栏取色 | [`023-mobile-web.md`](./issues/023-mobile-web.md) |
| `#024` | 用 9 种程序化呼吸点阵替代生图时的单调转圈，搭配 9 种带边缘折射与色散的出图转场，支持任意组合与实时调参 | [`024-image-loading.md`](./issues/024-image-loading.md) |
| `#025` | 悬停延时的核心是根据用户意图动态响应：涵盖组内热启动、移入容错、按体量定快慢与级联防误触 4 条交互设计准则及可交互演示 | [`025-hover-timing.md`](./issues/025-hover-timing.md) |
| `#026` | 浮层避让的核心是先划定可用范围再动态定位：涵盖菜单翻转与限高、弹窗头尾常驻、Tooltip 八向换位与跟随回差、避开吸顶吸底固定栏 4 条交互准则及可交互演示 | [`026-overlay-avoidance.md`](./issues/026-overlay-avoidance.md) |
| `#027` | 组件与元素的入场由位移、形变和透明度组合而成：涵盖适度的惯性与回弹、从触发器方向展开、先快后慢的节奏、关联元素联动与容器内容错开入场 5 条动效设计原则 | [`027-elastic-entrances.md`](./issues/027-elastic-entrances.md) |
| `#028` | 围绕维持布局稳定与连续的 4 条设计原则，拆解图片与媒体占位、按钮状态过渡、表单提示留行、等宽数字、导航选中态，以及滚动条、网页字体与顶部横幅等常见布局偏移的处理方式 | [`028-layout-shift.md`](./issues/028-layout-shift.md) |
| `#029` | 当界面里的文字和组件放不下时，如何隐藏重复部分、用渐变遮罩提示滚动、按需显示 Tooltip，以及通过简化组件腾出空间 | [`029-text-overflow.md`](./issues/029-text-overflow.md) |
| `#030` | AI 流式文字的 5 种出现效果，并说明如何通过缓冲稳住节奏、按场景选择入场粒度（逐字母、逐词、逐句），附参数滑块与改造 Prompt | [`030-streaming-text.md`](./issues/030-streaming-text.md) |
| `#031` | 从数学曲线、物理与天体运动中寻找灵感，为 AI Agent 的思考、工作、等待、完成与出错 5 种状态设计加载动画：12 种闭合图形按参数驱动、状态间按弧长连续形变，附 Agent 界面布局建议与改造 Prompt | [`031-agent-loaders.md`](./issues/031-agent-loaders.md) |
| `#032` | 自定义滚动条的 4 个基础做法与 AI 对话流中的 2 种导航新用法：跟随系统显示逻辑、细而淡且不占布局宽度、小容器限制滑块长度、横向滚动条吸底，以及在轨道上标出搜索结果与每轮对话，附改造 Prompt | [`032-scrollbars.md`](./issues/032-scrollbars.md) |
| `#033` | 一个界面要放下很多信息时，如何把层级关系展示清楚：用够用的最弱方式分隔、让位置承担含义、把零散的信息组织成块，以及让组件匹配信息的类型，附改造 Prompt | [`033-crowded-layouts.md`](./issues/033-crowded-layouts.md) |
| `#034` | 分层波形光效果（把 Bento 卡片的悬停光拆成底色、色相、高光、边缘白光与像素格 5 层，随波形起伏流动，搭配外围点阵与实时调参） | [`034-bento-cards.md`](./issues/034-bento-cards.md) |
| `#035` | 拆解 6 种数字变化动效（逐位滚动、数值计数、上下滑动、弹跳、模糊切换与翻页）的适用场景，以及等宽数字、宽度过渡与克制选型的设计原则，附参数滑块与改造 Prompt | [`035-number-transitions.md`](./issues/035-number-transitions.md) |
| `#036` | 拆解侧边栏的 3 种桌面样式（分割、悬浮、内嵌）与移动端导航方式，涵盖边距圆角、折叠细节、第二栏宽度分配、状态保持与可访问性，附改造 Prompt | [`036-sidebar-styles.md`](./issues/036-sidebar-styles.md) |
<!-- AUTO-SYNC:README-TABLE:END -->

---

## 🙏 支持原作者 / Support the Original Author

- 原作者网站（免费持续日更 + 交互式 Live Demo）：[**https://vibedesign.tips**](https://vibedesign.tips/)
- 在 X 上关注枯白 Kubai：[**@Kubai087**](https://x.com/Kubai087)
- 原作者开源的另一款动态图标库 + Agent Skill：[**kubai087/kubai-icons**](https://github.com/kubai087/kubai-icons)

> 如原作者团队有官方汇总仓库发布或对本社区整合版本有任何建议与下架需求，请随时联系或提交 Issue，我们将第一时间配合更新或归档。

## 📄 License

本仓库的整理结构、汇总 `SKILL.md` 索引与安装脚本采用 [MIT License](./LICENSE)；`issues/` 中收录的原始单期中文文案及提示词规范著作权归原作者 **枯白 Kubai (`@Kubai087`)** 所有，仅限学习参考与个人 AI 辅助开发使用。
