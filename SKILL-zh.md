---
name: pc-wireframe-flow
description: >
  生成中保真度的 PC 桌面端线框稿流程图或可交互原型，输出为单个自包含的 HTML 文件，
  严格遵循 Ant Design 5.x 设计规范。产出物为暖色调纸质感点阵画布，浏览器窗口 mockup
  （1440×810，16:9）在横向 Rail 中纵向排列（每行一屏），每个页面右侧配有描述面板。
  页面之间通过垂直虚线箭头和操作标签串联。同时支持可交互的单窗口 Demo，采用 Workbench
  双栏布局（Stage + sticky HUD 卡片面板），使用 iOS 弹性缓动曲线、Modal/Popconfirm
  缩放动画、Toast 滑入通知、backdrop-blur 遮罩和细滚动条。
  强制遵循 Ant Design 5.x：品牌蓝 #1677FF，8px 网格，语义化 token 命名，
  PingFang SC + Inter 字体栈，14px 基准字号，深色系统顶栏 + 侧边栏 + 内容区布局，
  标准组件原子，按钮上直接标注交互热点。
  使用场景：画PC端线框稿, 做后台流程, B端流程图, 企业系统设计, design a PC feature flow,
  draw a backend management page flow, visualize a B-side/enterprise user journey,
  make an admin/dashboard flow canvas, build a clickable PC demo / 可交互PC demo,
  design an ant design page.
  不适用于：移动端/iOS 流程、高保真 Figma 级视觉稿。
---

# PC 端线框稿流程

从 PRD / 需求文档生成中保真度线框稿 HTML 文档。严格遵循 Ant Design 5.x 设计语言，
面向企业级/B端产品。

---

## 模式检测

在开始 Recipe 之前，检测用户意图：

```
如果用户提到 "demo" 或 "可交互" 或 "能点" 或 "原型" 或 "交互原型"
  → mode = Interactive（完整流程画布 + HUD/State/Router）
否则如果用户提到 "流程" 或 "flow" 或 "多个页面" 或 PRD 包含 ≥ 2 个步骤
  → mode = FlowCanvas（完整 Recipe：Rails + 箭头 + 描述面板）
否则
  → mode = SinglePage（单个 WindowFrame，跳过 rails/箭头）
```

| 模式 | 行为 |
|------|------|
| **SinglePage** | 单个 `.browser-window` 框架。跳过 rails、箭头、描述面板。 |
| **FlowCanvas** | 完整 Recipe：2–5 条 rails，垂直连接器，右侧描述面板。 |
| **Interactive** | FlowCanvas + 加载 `rules/interactive-mode.md` 实现 HUD/State/Router。 |

当用户意图模糊时（如"帮我画个XX"），先问一个澄清问题再开始。

---

## 文件索引

| 何时加载 | 文件 | 包含内容 |
|----------|------|----------|
| 每次输出 | `rules/component-css.md` §1 | `:root` CSS token 定义（逐字复制） |
| 每次输出 | `rules/design-rules.md` | 设计规则（间距、颜色纪律、导航、空态/结果态规则） |
| Recipe 步骤 3 | `rules/component-css.md` §1–11 | 布局模式（窗口框架、侧边栏、卡片、筛选、表格） |
| Recipe 步骤 3 | `rules/component-atoms.md` | 工具类原子（标签、分页、步骤条、提示、表单、描述列表、热点） |
| mode = Interactive | `rules/interactive-mode.md` | HUD 面板 CSS + State/Router/updateHUD() 契约 |
| 参考 | `examples/inventory-management-flow.html` | 完整示例（供模式参考） |

---

## Recipe

### 步骤 1 — 解析与规划

1. 阅读用户的 PRD/需求文档。提取：入口点、主工作流、列表/详情/表单模式、
   Modal/Drawer 交互、终态页面（空态、错误、成功）。
2. 将每个页面归入 6 种布局变体之一：

| 变体 | 适用场景 | 从 component-css.md 加载 |
|------|----------|--------------------------|
| `Dashboard` | KPI 统计 + 卡片 | §6 统计卡片 |
| `List+Filter` | 搜索/筛选 + 表格 + 分页 | §7 工具栏与筛选, §9 表格, component-atoms.md §2 |
| `Form` | 数据录入、新增/编辑 | §8 输入框与按钮 → component-atoms.md §5 |
| `Detail` | 只读信息展示 | §6 描述列表 → component-atoms.md §6 |
| `Result` | 成功/失败终态页 | component-atoms.md §4 Alert |
| `Empty` | 无数据状态 | component-atoms.md §7 Empty |

3. 填写规划表：

```
| ID  | Rail | 页面名称   | 布局变体     | 关键组件                    |
|-----|------|------------|--------------|----------------------------|
| P0  | 0    | 系统首页   | Dashboard    | 统计卡片、侧边栏             |
| P1  | 1    | 库存列表   | List+Filter  | 表格、筛选、分页             |
| P2  | 1    | 入库操作   | Form (Modal) | 表单、下拉选择、通知提示      |
| ... | ...  | ...        | ...          | ...                        |
```

4. 拆分为 2–5 条 rails。每条 rail 1–4 个页面，总计 ≤ 12 个页面。

### 步骤 2 — 输出骨架

1. 读取 `rules/component-css.md` §1 — 将完整的 `:root` CSS 块复制到 `<style>` 标签中。
2. 从 `<!doctype html>` 写到 `<body>`：
   - 点阵画布容器（`.canvas`，padding 40px）
   - `@StewieY` 署名（位于 canvas-header 右侧 meta）
   - 画布标题栏（标题、meta 描述、右侧 meta 含日期）
   - Rail 容器（SinglePage 模式下跳过）
   - **不含 spec cards 页脚**（已移除 — 与逐屏描述面板功能重复）

### 步骤 3 — 渲染页面（循环）

对规划表中的每个页面：

1. 从 `rules/component-css.md` 读取对应布局变体的 CSS 段落。
2. 从 `rules/design-rules.md` 读取间距、颜色纪律、导航规则。
3. 组合：**深色系统顶栏**（48px, `background:var(--N130)`）> `WindowFrame (§3)` > `Sider (§4)` + `AppMain (§5)` > 布局变体模式。
4. 每个页面包含：
   - `id`：P0..P12
   - `name`：使用用户语言的名词短语
   - **右侧描述面板**（`.window-desc`）：ID 徽章（`P1 · RAIL 1 · 1/3`）、标题、`·` 前缀的无序列表
   - 真实数据（禁止 lorem ipsum，禁止使用张三/John Doe 等占位名）

### 步骤 4 — 连接 Rails

**SinglePage 模式下跳过。**

1. 每条 rail 使用**纵向布局**：每行一个页面（`flex-direction: column`）、左对齐。
2. Rail 结构：
   ```
   .rail
     .rail-label
     .rail-windows (flex-direction: column, align-items: flex-start, padding-left: 24px, padding-top: 12px, gap: 36px)
       .window-row (flex, gap: 56px)
         .window-col (页面 + 连接器)
           .browser-window (1440px × 738px 内容区 + 48px 顶栏 + 38px 浏览器栏 ≈ 824px 总高度)
           .v-connector (垂直向下箭头，可选)
         .window-desc (max-width: 280px, padding-top: 36px)
           .window-desc-id (如 "P1 · RAIL 1 · 1/3")
           .window-desc-title
           ul > li (· 前缀，3 条要点)
   ```
3. 在 rail 内的页面之间添加**垂直连接器**（`.v-connector`） — 向下箭头 + 中文操作标签（"点击「入库」按钮"、"点击「+ 新增物料」按钮"）。
4. 每条 rail 至少一个 `.btn-hotspot` — 虚线外框 + 标注标签，直接标注在页面**内部**的交互按钮上。
5. Rail 标签格式：`Rail 0N · 中文标题 · English subtitle`。

### 步骤 5 — 校验（Checklist）

**执行以下检查清单。在声明产出完成前修复所有违规项。**

---

## 检查清单

### 布局与结构
- [ ] 浏览器窗口：宽度 **1440px**，内容高度 **738px**（含浏览器栏 + 顶栏总高约 810px，16:9）
- [ ] **深色系统顶栏**（48px，`background:var(--N130)`，白色文字 + 系统名称）每页必现
- [ ] 侧边栏（200px）+ 页面头 + 内容区布局在每个非 Modal 页面必现
- [ ] 侧边栏：选中态使用 `var(--blue-light)` 背景，active 菜单项左侧有蓝色边框强调
- [ ] 页面头：面包屑 `font-size:12px` 描述色，标题 `font-size:18px` weight 600
- [ ] **Rail 布局**：`flex-direction: column`，每行一屏，`align-items: flex-start`，`padding-left: 24px`，`padding-top: 12px`，`gap: 36px`
- [ ] **Window row**：`flex` 布局，窗口与描述面板间距 `gap: 56px`
- [ ] **右侧描述面板**（`.window-desc`，max-width: 280px，padding-top: 36px）每屏必现
- [ ] 描述面板格式：ID 徽章（`P1 · RAIL 1 · 1/3`）+ 标题 + `·` 前缀列表（3 条）
- [ ] **垂直连接器**（`.v-connector`）在 rail 内页面之间 — 向下箭头 + 操作标签
- [ ] **筛选栏**：搜索框（260px × 36px）+ 下拉筛选 + **查询按钮**（主按钮）+ **重置按钮**（默认按钮）在同一行
- [ ] **新增按钮**（如"+ 新增物料"）在筛选栏下方独立一行，左对齐
- [ ] 表格：四边均有 `padding: 16px 20px`
- [ ] 分页：右对齐（`justify-content:flex-end`），页码按钮 32px

### 颜色与 Token
- [ ] 所有 CSS 使用语义化命名（`--blue`、`--N000`–`--N140`、`--green`、`--red`、`--orange`）
- [ ] `--blue`（#1677FF）仅用于：主按钮、侧边栏激活项、链接、焦点环、热点外框
- [ ] `--red`（#FF4D4F）仅用于：销毁性按钮、错误标签、删除文字按钮
- [ ] 卡片边框使用 `--N060`，卡片背景使用 `--N000`
- [ ] 主按钮：`background: var(--blue); color: #fff`

### 字体排印
- [ ] 字体栈：`PingFang SC` 优先，系统级回退
- [ ] 数字字体：`SF Mono`、`JetBrains Mono`、`Consolas` 等宽字体栈用于数据列
- [ ] 每屏最多 2 个字重（400 + 600），基准正文字号 `font-size: 14px`
- [ ] 任何地方禁止手写体/草书字体

### 动效与交互
- [ ] 浏览器窗口 hover：`translateY(-2px)` + 增强阴影
- [ ] 表格行 hover 使用 `--N030` 背景
- [ ] 按钮过渡：`all 0.15s` 用于 hover 状态变化

### 内容质量
- [ ] 每个页面有右侧描述面板，含 3 条 `·` 前缀要点
- [ ] 每个垂直连接器有中文操作标签（"点击「入库」按钮"等）
- [ ] 每个状态列使用 `<span class="tag tag-*">`，禁止纯文本
- [ ] 每条 rail 至少一个 `.btn-hotspot`（虚线外框 + 标注，直接位于页面**内**的按钮上）
- [ ] 真实数据（禁止 lorem ipsum，禁止张三/John Doe 等占位名）
- [ ] 表格至少 3 列 + 3 行数据

### 特殊规则
- [ ] 空态：占位插图 + 操作按钮（不仅仅是文字）
- [ ] 结果/终态页面：提供 ≥ 2 个后续操作出口按钮
- [ ] `@StewieY` 署名：位于 canvas-header 右侧 meta
- [ ] 单个自包含 HTML，无外部 JS 依赖，无需 CDN 字体
- [ ] **所有页面均在各自 rail 的 `rail-windows` div 内** — 禁止 rail 外的孤立页面

---

## 速查表

**最常见的 AI 错误 — 优先检查这些：**

1. **Rail 结构**：每个页面必须位于 `.rail > .rail-windows > .window-row` 内 — 禁止浮在外部。
2. **深色顶栏**：每个页面以深色系统顶栏开头（48px N130 背景）。不要遗漏。
3. **一行一屏**：Rails 使用 `flex-direction: column`，每个 `.window-row` 只含一个页面 + 其描述面板。
4. **热点在按钮上**：标注直接位于按钮本身（`outline: 2px dashed var(--blue)`） — 不是浮在页面外的说明。
5. **描述面板**：每个页面配有右侧 `.window-desc`，含 ID 徽章 + `·` 前缀列表（3 条）。
6. **筛选布局**：查询+重置按钮在筛选行内（不是独立的卡片）。新增按钮在筛选栏下方、表格上方。
7. **表格边距**：表格容器始终 `padding: 16px 20px` — 不是零边距。

## 参考

`examples/inventory-management-flow.html` — 完整示例（库存管理系统 · 12 页面 · 4 Rails），演示：1440px 窗口框架、深色顶栏、
200px 侧边栏、纵向 rail 布局、含描述面板的 window-row、筛选 + 查询/重置 + 新增按钮模式、
带 16px 20px 边距的表格、v-connector 垂直箭头、btn-hotspot 热点标注。