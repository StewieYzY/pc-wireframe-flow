<!-- @toc
  §1  色彩纪律（behavior rules，token 定义见 component-css.md §1）
  §2  字体排版纪律（behavior rules）
  §3  间距 & 圆角 & 控件高度约束摘要
  §4  阴影克制规则
  §5  边框使用规则
  §6  导航选中态规则（最易出错）
  §7  PC 端 Hover 交互规则
  §8  布局模式约束（Filter / Add button / Table 顺序）
  §9  空状态强制规则
  §10 结果页强制规则
-->

# PC Wireframe Design Rules

> 本文件**只收录 component-css.md 没有的行为约束**。Token 定义、CSS 代码见 `component-css.md §1`；需要权威细节时 `web_fetch` 各节的 AD 规范链接，不要凭记忆猜测。

---

## §1 Color Discipline Rules

> Token 完整定义见 `component-css.md §1`。权威规范：[colors](https://ant.design/docs/spec/colors-cn.md)

### 1.2 色彩纪律（不可违反）

- **Primary CTA 唯一性**：每个内容区域只能有一个 `--blue` 主按钮。第二个操作用 Default 按钮，第三个用 Text 按钮。
- **--red 克制**：`--red` 仅用于销毁性操作（删除/清空）、表单错误状态、错误 Tag。不用于普通次要操作的"取消"按钮。
- **--blue 非装饰色**：品牌蓝不做背景填充、渐变、纯装饰用途。仅用于主按钮、激活菜单项、链接、焦点环。
- **段落文字不落在彩色背景上**：Alert / Tag 背景色上只放短标签文字，不放多行段落。
- **价格主色用 --N140**：主价格数字用 `--N140`（近黑），不用红色。促销/优惠价可用 `--red`，但须克制。

---

## §2 Typography System

> Token 定义见 `component-css.md §1`。权威规范：[font](https://ant.design/docs/spec/font-cn.md)

### 2.1 字体纪律
- **每屏最多 2 个字重**：Regular (400) 用于正文；SemiBold (600) 用于标题/强调。
- **禁止手写体 / 草书字体**：任何地方均不得出现 `cursive`、`Caveat`、`Dancing Script`。
- **数字等宽**：所有表格数字、金额、统计数字必须加 `font-variant-numeric: tabular-nums`。

### 2.2 Type Scale（PC 端字号）

```
Level    Token              Size    Weight  Line-height  Usage
──────── ────────────────── ─────── ─────── ──────────── ────────────────────
H2       fontSizeHeading2   30px    600     1.27         Page-level hero title
H3       fontSizeHeading3   24px    600     1.33         Section title
H4       fontSizeHeading4   20px    600     1.40         Card title, drawer title
H5       fontSizeHeading5   16px    600     1.50         Sub-section, sidebar group
Base     fontSize           14px    400     1.57         Body, table cell, label
SM       fontSizeSM         12px    400     1.67         Caption, meta, tag text
XS       —                  11px    400     1.70         Monospace annotation only
```

---

## §3 Spacing System（8px grid）

> 权威规范：[layout](https://ant.design/docs/spec/layout-cn.md)

所有间距值为 4px 倍数; **prefer multiples of 8px**:

**8px 网格**：所有间距为 4px 倍数，优先 8px 倍数。表格容器内边距 `16px 20px`（必须）。

Rail-specific spacing（必须精确遵守）：
  Rail label margin-bottom: 32px
  Rail windows padding-left: 24px
  Rail windows padding-top: 12px
  Window rows gap: 36px (between screens in same rail)
  Window-to-desc gap: 56px
  Desc panel padding-top: 36px
  Desc panel max-width: 280px
  Table container padding: 16px 20px (all sides)
```

---

## §4 Border & Radius System

> 圆角分组（同组内不混用）：按钮/输入框 = `--radius`(8px)；Tag = `--radius-sm`(2px)。

```
Token              Value   Usage
──────────────── ─────── ────────────────────────────────────────
lineWidth          1px     Default border width
lineWidthBold      2px     Focus ring, selected state border
borderRadius       6px     Button, Input, Select (controlHeight group)
borderRadiusSM     4px     Tag, Badge, small chip
borderRadiusLG     8px     Card, Panel, Drawer, Modal
borderRadiusOuter  12px    Browser window frame outer
```

**Rule: 不在同一组件组内混用 `borderRadius`(6px) 和 `borderRadiusLG`(8px)。**

---

## §5 Control Height System

> 控件高度四档，禁止任意高度：

```
Token                  Value   Usage
────────────────────── ─────── ────────────────────────────────
controlHeightSM        24px    Small button (btn-sm), small tag action
controlHeight          36px    Default input, select, button (primary size)
controlHeightLG        40px    Large input (login form, search bar)
controlHeightXL        48px    Hero CTA (result pages, landing), dark system top bar
```

**All interactive controls must use one of these five height values. No arbitrary heights.**

Button base height is **36px** (not 32px). Small variant (`btn-sm`) is 28px.

---

## §6 Shadow System

> 权威规范：[shadow](https://ant.design/docs/spec/shadow-cn.md)

阴影克制原则：

```
Context              Shadow value                                    Rule
──────────────────── ─────────────────────────────────────────────  ───────────────────────────
Browser window frame 0 2px 8px rgba(0,0,0,.06), 0 8px 28px rgba(0,0,0,.09)  ✅ Always present
Modal / Drawer       0 6px 16px rgba(0,0,0,.12), 0 3px 6px rgba(0,0,0,.06)  ✅ Overlay only
Primary Button       0 2px 0 rgba(22,119,255,.10)                            ✅ Only .btn-p
Notification toast   0 6px 16px rgba(0,0,0,.12)                              ✅ Floating element
Card                 none — use 1px var(--N060) border instead       ❌ No card shadow
Tag / Chip / Badge   none                                                     ❌ No shadow
Table row            none — use var(--N030) bg on hover instead        ❌ No shadow
```

---

## §7 Line & Border Usage

- **--N070 (`#D9D9D9`)** — default: input borders, sider-content divider, table outer border.
- **--N050 (`#F0F0F0`)** — subtle: card inner dividers, table row separators, form item separators.
- **colorSplit** — horizontal rule / `<Divider>` component.
- Never use `box-shadow` to simulate a border.

---

## §8 Navigation System

> 权威规范：[navigation](https://ant.design/docs/spec/navigation-cn.md)

### 8.0 System Top Bar（全局顶栏）

**Every page must begin with a dark system top bar** before the sider+content layout:

```html
<div style="padding:12px 20px;background:var(--N130);color:#fff;font-size:15px;font-weight:600;display:flex;align-items:center;gap:10px;">
  <span>🏭</span> 系统名称
</div>
```

- Height: 48px (12px padding × 2 + content)
- Background: `var(--N130)` (#1F1F1F)
- Text: white, 15px, weight 600
- System icon on left, name text follows

### 8.1 Sider Menu

```
Structure:
  .sider (200px, background var(--N000), right border 1px var(--N060))
  ├── .sider-logo (64px tall, logo + product name)
  └── .menu
      ├── .mi (parent menu item)  ← has chevron ▶, rotates 90° when open
      │   ├── .mi-icon (16px, centered)
      │   ├── span (label)
      │   └── .mi-chevron (▶, margin-left:auto)
      └── .mi-sub (child menu item, indent 40px from left)
          └── ::before pseudo (connector dot/line)
```

**选中态规则（Critical）：**
- **选中菜单项**：加 `--blue-light` 背景 + `--blue` 文字 + 左侧 3px `--blue` 实色边框
- **未选中菜单项**：`colorTextSecondary` 灰色文字，左侧 3px 透明边框
- **叶子菜单项样式**：padding 10px 16px, font-size 13px, gap 8px for icon
- 侧边栏使用浅色背景（`var(--N000)`），不使用深色主题

### 8.2 Page Header

```
.page-header (padding: 16px 20px, border-bottom: 1px solid var(--N050))
├── .breadcrumb (left, font-size: 12px, color: var(--N090))
│   └── .page-title (font-size: 18px, weight 600, color: var(--N130))
└── optional action buttons (right)
```

---

## §9 PC-Specific Interaction Rules

### 9.1 Window Size & Layout

**FlowCanvas 模式**：
- Browser window: **1440px** wide, content area **738px** tall (16:9 aspect ratio). Total ~810px with chrome bar + system top bar.
- Sidebar: **200px** fixed width, light background (`var(--N000)`) with right border
- Windows arranged **one per row** (vertical), not horizontally side-by-side

**Interactive 模式**：
- Browser shell: **1280px** wide, 内容区 **684px** 高（sys-bar 44px + ad-layout 684px = 728px body），使用 `.browser-shell` 而非 `.browser-window`
- Workbench 双栏 grid 布局：`1fr 340px`，gap 48px，padding 48px
- `.hud` 面板 `position: sticky; top: 48px`，白色卡片圆角 10px
- 画布背景使用暖色网点（`--bg: #f6f5f1`, `--bg-dot: #d9d7d0`, 28px 间距）

### 9.2 Hover Interactions

```css
/* Browser window hover lift — FlowCanvas only */
.browser-window:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 16px -8px rgba(0,0,0,0.16), 0 9px 28px 0 rgba(0,0,0,0.12);
}

/* Table row hover */
.ad-table tr:hover td {
  background: var(--N030);
}

/* Button hover */
.btn-default:hover { color: var(--blue); border-color: var(--blue); }
.btn-primary:hover { background: var(--blue-hover); }
.btn-text:hover { background: var(--blue-light); }
.btn-danger:hover { background: var(--red-light); }

/* Button active feedback */
.btn:active { transform: scale(.96); filter: brightness(.95); }
```

### 9.3 Modal & Overlay Patterns

**Interactive 模式**（使用 iOS 弹性缓动曲线 + backdrop blur）**：**

```css
/* Modal — position:absolute 在 .ad-content 内 */
.modal-overlay {
  position: absolute; inset: 0;
  background: rgba(20,21,26,.32);
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  display: flex; align-items: center; justify-content: center; z-index: 100;
  opacity: 0; pointer-events: none;
  transition: opacity var(--dur-s) var(--ease-ios);
}
.modal-overlay.open { opacity: 1; pointer-events: auto; }
.modal {
  background: var(--N000); border-radius: 8px;
  box-shadow: 0 12px 40px rgba(12,18,28,.18);
  width: 620px; max-height: 85%; overflow: auto;
  transform: scale(.92);
  transition: transform var(--dur-s) var(--ease-ios);
}
.modal-overlay.open .modal { transform: scale(1); }

/* Popconfirm — same pattern, smaller centered card */
.popconfirm { /* same overlay pattern as modal-overlay */ }
.pc-box { width: 460px; padding: 32px 28px; text-align: center; }

/* Toast — fixed top-right, slide-in from right */
.toast {
  position: absolute; top: 12px; right: 16px; z-index: 200;
  opacity: 0; transform: translateX(20px);
  transition: all var(--dur-s) var(--ease-ios);
  border-left: 3px solid var(--green);
}
.toast.show { opacity: 1; transform: translateX(0); }
```

**FlowCanvas 模式**（原有简化样式）**：**
```
Modal centered on top of dimmed page background.
Notification appears at top-right corner.
Drawer slides in from right side.

```css
.modal-overlay { position:fixed; inset:0; background:rgba(0,0,0,0.45); display:flex;
  align-items:center; justify-content:center; z-index:1000; }
.modal { background:var(--N000); border-radius:var(--radius); box-shadow:var(--shadow);
  width:600px; max-height:80vh; overflow:auto; }
.notification { position:fixed; top:24px; right:24px; padding:12px 20px;
  background:var(--N000); border-radius:var(--radius); box-shadow:var(--shadow);
  font-size:13px; display:flex; align-items:center; gap:10px; z-index:2000; }
```

---

## §10 Empty State Rules（强制行为规则）

> 权威规范：[research-empty](https://ant.design/docs/spec/research-empty-cn.md)

**任何空列表、搜索无结果、无数据场景，必须包含：**
1. `.ph` 占位插图（斜线矩形 + 描述文字）
2. 明确的后续操作按钮（"去新建"、"重置筛选"、"返回列表"）

严禁只显示文字提示（如"暂无数据"）而不提供操作引导。

```html
<div class="ant-empty">
  <div class="ph" style="width:120px;height:80px">[ 空状态插图 ]</div>
  <div class="empty-desc">暂无符合条件的订单</div>
  <button class="btn btn-p">重置筛选条件</button>
</div>
```

---

## §11 Result State Rules（强制行为规则）

> 权威规范：[research-result](https://ant.design/docs/spec/research-result-cn.md)

**任何操作成功/失败的终态页面，必须包含后续步骤引导：**

```
✅ 操作成功 → 提供 "返回列表" + "查看详情" 至少两个出口
❌ 操作失败 → 提供 "重新提交" + "返回" 至少两个出口
⚠️ 处理中   → 显示预计完成时间 + "查看进度" 链接
```

严禁终态页只有一行"操作成功"/"网络错误"文字，无任何后续引导。