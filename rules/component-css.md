<!-- @toc
  L1-3    Overview
  L5-110  §1 :root CSS tokens (copy-paste block)
  L112-155 §2 Canvas structure
  L157-195 §3 Browser window frame (.win, .win-bar, .win-body)
  L197-265 §4 Sider menu (.sider, .mi, .mi-sub, .sider-logo)
  L267-295 §5 App main area (.app-main, .page-hdr, .page-body)
  L297-335 §6 Cards (.card, .stat-row, .stat)
  L337-345 §7 Toolbar (.toolbar)
  L347-355 §8 Filter pattern (.filter-item, .filter-lbl)
  L357-395 §9 Inputs & Buttons (.inp, .sel, .btn variants)
  L397-410 §10 Tabs (.tabs-bar, .tab)
  L412-495 §11 Table (.tbl, colgroup, pagination)
-->

# PC Wireframe Component CSS

Complete CSS reference for all PC wireframe component atoms. Each section can be read independently — use the TOC above to jump to the pattern you need.

---

## §1 :root CSS Tokens

Copy this block verbatim into every HTML output:

```css
:root {
  /* ── Brand ───────────────────────────────── */
  --blue:         #1677FF;
  --blue-light:   #E6F4FF;
  --blue-hover:   #4096FF;
  --blue-active:  #0958D9;

  /* ── Semantic colors ─────────────────────── */
  --green:        #52C41A;
  --green-light:  #F6FFED;
  --red:          #FF4D4F;
  --red-light:    #FFF2F0;
  --orange:       #FA8C16;
  --orange-light: #FFF7E6;

  /* ── Neutral scale (N000=white → N140=black) ── */
  --N000: #FFFFFF;
  --N030: #FAFAFA;
  --N040: #F5F5F5;
  --N050: #F0F0F0;
  --N060: #E8E8E8;
  --N070: #D9D9D9;
  --N080: #BFBFBF;
  --N090: #8C8C8C;
  --N100: #595959;
  --N110: #434343;
  --N120: #262626;
  --N130: #1F1F1F;
  --N140: #000000;

  /* ── Typography ───────────────────────────── */
  --font: "PingFang SC", -apple-system, BlinkMacSystemFont, "Segoe UI", "Inter", sans-serif;
  --font-mono: "SF Mono", "JetBrains Mono", "Consolas", monospace;

  /* ── Radius ───────────────────────────────── */
  --radius-sm: 2px;
  --radius:    8px;
  --radius-lg: 999px;

  /* ── Shadows ──────────────────────────────── */
  --shadow-sm: 0 1px 2px 0 rgba(0,0,0,0.03), 0 1px 6px -1px rgba(0,0,0,0.02);
  --shadow:    0 3px 6px -4px rgba(0,0,0,0.12), 0 6px 16px 0 rgba(0,0,0,0.08), 0 9px 28px 8px rgba(0,0,0,0.05);
  --shadow-heavy: 0 30px 70px rgba(12,18,28,.12), 0 6px 16px rgba(12,18,28,.05);

  /* ── Canvas background ────────────────────── */
  --bg:           #f6f5f1;
  --bg-dot:       #d9d7d0;

  /* ── Motion curves ────────────────────────── */
  --ease-ios:       cubic-bezier(0.32, 0.72, 0, 1);
  --ease-ios-emph:  cubic-bezier(0.20, 0.90, 0.10, 1);
  --ease-ios-tap:   cubic-bezier(0.25, 0.46, 0.20, 1);
  --dur-xs: 180ms;
  --dur-s:  240ms;
  --dur-m:  400ms;
}
```

---

## §2 Canvas Structure

**FlowCanvas 模式**（线框稿画布）**：**

```
Canvas (dot-grid background, padding 40px)
│
├── Canvas Header
│   ├── Title (feature name)
│   ├── Meta description
│   └── @StewieY signature + date (right meta)
│
├── Rails (flex-direction: column, gap: 48px)
│   ├── Rail 0N (.rail)
│   │   ├── Rail label (.rail-label)
│   │   └── Rail windows (.rail-windows, column, left-aligned)
│   │       ├── .window-row (flex, gap: 56px)
│   │       │   ├── .window-col (browser-window + v-connector)
│   │       │   └── .window-desc (right description panel)
│   │       └── ... more window-rows
│   └── Rail 0N+1 ...
│
└── Max 5 rails, ≤ 12 screens total. No spec cards footer.
```

```css
.canvas {
  padding: 40px;
  min-height: 100vh;
  background-image: radial-gradient(circle at 1px 1px, var(--bg-dot) 1px, transparent 0);
  background-size: 28px 28px;
  background-color: var(--bg);
}
```

**Interactive 模式**（可交互 Demo）**：**

使用 Workbench 双栏布局替代单栏 Canvas：

```
Workbench (grid: 1fr 340px, gap: 48px, padding: 48px)
├── Stage (居中展示浏览器窗口)
│   └── .browser-shell
└── HUD Panel (sticky, 白色卡片)
```

```css
.workbench {
  min-height: 100vh;
  display: grid;
  grid-template-columns: 1fr 340px;
  gap: 48px;
  padding: 48px;
  align-items: start;
  background:
    radial-gradient(circle at 1px 1px, var(--bg-dot) 1px, transparent 0) 0 0 / 28px 28px,
    linear-gradient(var(--bg), var(--bg));
}
.stage {
  display: flex;
  justify-content: center;
  align-items: flex-start;
  padding-top: 8px;
}
```

---

## §3 Browser Window Frame

**FlowCanvas 模式** — `.browser-window`（1440px 宽，浮于画布上，支持 hover 浮起）**：**

```
.browser-window (width: 1440px, 16:9 ratio)
├── .window-label (positioned top-left outside frame, blue tag)
├── .browser-chrome (38px, background #F5F5F5)
│   ├── .browser-dots (red · yellow · green, 12px each, gap 7px)
│   └── .browser-url (URL bar, monospace font)
└── .browser-body
    ├── System top bar (48px, background var(--N130), white text)
    └── .ad-layout (height: 738px, display:flex)
        ├── .ad-sidebar (200px, light bg)
        └── .ad-content (flex:1)
```

Shadow: `var(--shadow)`. Hover: `translateY(-2px)` + enhanced shadow.

```css
.browser-window { width:1440px; flex-shrink:0; position:relative;
  background:var(--N000); border-radius:var(--radius);
  box-shadow:var(--shadow); border:1px solid var(--N060);
  transition: transform 0.2s, box-shadow 0.2s; }
.browser-window:hover { transform:translateY(-2px);
  box-shadow:0 6px 16px -8px rgba(0,0,0,0.16),0 9px 28px 0 rgba(0,0,0,0.12); }
.browser-chrome { background:var(--N050); border-radius:var(--radius) var(--radius) 0 0;
  padding:10px 14px; display:flex; align-items:center; gap:10px;
  border-bottom:1px solid var(--N060); }
.browser-dots { display:flex; gap:7px; }
.browser-dots span { width:12px; height:12px; border-radius:50%; }
.browser-dots span:nth-child(1) { background:#FF5F57; }
.browser-dots span:nth-child(2) { background:#FFBD2E; }
.browser-dots span:nth-child(3) { background:#28C840; }
.browser-url { flex:1; background:var(--N000); border-radius:6px; padding:5px 12px;
  font-size:13px; color:var(--N090); font-family:var(--font-mono);
  border:1px solid var(--N060); text-align:center;
  overflow:hidden; text-overflow:ellipsis; white-space:nowrap; }
.browser-body { padding:16px; }
.window-label { position:absolute; top:-28px; left:12px;
  font-size:13px; font-weight:600; color:var(--blue);
  font-family:var(--font-mono); background:var(--blue-light);
  padding:2px 10px; border-radius:var(--radius-sm); white-space:nowrap; }
.ad-layout { display:flex; height:738px; }
```

**Interactive 模式** — `.browser-shell`（1280px 宽，更重阴影，圆角 10px，作为 Stage 中心元素）**：**

```
.browser-shell (width: 1280px, 深阴影 + 圆角卡片风格)
├── .browser-chrome-row (40px 高浏览器装饰条)
│   ├── .browser-dots
│   └── .browser-url-bar (当前 URL，由 Router 动态更新)
├── .sys-bar (44px 深色系统顶栏，文字白色)
└── .ad-layout (684px 高)
    ├── .ad-sidebar
    └── .ad-content
```

```css
.browser-shell {
  width: 1280px;
  border: 1px solid var(--N040);
  border-radius: 10px;
  background: var(--N000);
  overflow: hidden;
  box-shadow: var(--shadow-heavy);
}
.browser-chrome-row {
  height: 40px;
  background: var(--N050);
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 0 14px;
  border-bottom: 1px solid var(--N060);
}
.browser-url-bar {
  flex: 1;
  background: var(--N000);
  border-radius: 6px;
  padding: 4px 12px;
  font-size: 13px;
  color: var(--N090);
  font-family: var(--font-mono);
  border: 1px solid var(--N060);
  text-align: center;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.sys-bar {
  height: 44px;
  padding: 0 20px;
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 14px;
  font-weight: 600;
  color: #fff;
  background: var(--N130);
}
```

### System Top Bar (inside browser-body, before ad-layout)

```html
<div style="padding:12px 20px;background:var(--N130);color:#fff;font-size:15px;font-weight:600;display:flex;align-items:center;gap:10px;">
  <span>🏭</span> 系统名称
</div>
```

---

## §4 Sider Menu

```html
<div class="ad-sidebar">
  <div class="ad-sidebar-item active">
    <span class="icon">📦</span> 库存管理
  </div>
  <div class="ad-sidebar-item">
    <span class="icon">🧱</span> 物料管理
  </div>
  <div class="ad-sidebar-item">
    <span class="icon">🏗️</span> 仓库管理
  </div>
</div>
```

```css
.ad-sidebar { width:200px; background:var(--N000);
  border-right:1px solid var(--N060); padding:10px 0;
  display:flex; flex-direction:column; gap:2px; flex-shrink:0; }
.ad-sidebar-item { padding:10px 16px; font-size:13px; color:var(--N100);
  cursor:default; border-left:3px solid transparent;
  transition:all 0.15s; display:flex; align-items:center; gap:8px; white-space:nowrap; }
.ad-sidebar-item.active { background:var(--blue-light); color:var(--blue);
  border-left-color:var(--blue); font-weight:500; }
.ad-sidebar-item .icon { font-size:14px; width:16px; text-align:center; }
```

---

## §5 App Main Area

```html
<div class="ad-content">
  <div class="page-header">
    <div>
      <div class="breadcrumb">模块名 /</div>
      <div class="page-title">页面标题</div>
    </div>
  </div>
  <!-- filter toolbar + table or form content -->
</div>
```

```css
.ad-content { flex:1; overflow:hidden; display:flex; flex-direction:column; }
.page-header { padding:16px 20px; border-bottom:1px solid var(--N050);
  display:flex; align-items:center; justify-content:space-between; }
.page-title { font-size:18px; font-weight:600; color:var(--N130); }
.breadcrumb { font-size:12px; color:var(--N090); margin-bottom:2px; }
```

---

## §6 Cards

```css
/* Dashboard stat cards — used on overview/home pages */
.stat-row { display:flex; gap:20px; padding:24px 20px; }
.stat-card { flex:1; background:var(--N000); border-radius:var(--radius);
  padding:24px; border:1px solid var(--N060); box-shadow:var(--shadow-sm); }
.stat-card-title { font-size:16px; font-weight:600; color:var(--N130); margin-bottom:4px; }
.stat-card-desc { font-size:13px; color:var(--N090); line-height:1.6; }
.num-badge { display:inline-flex; align-items:center; justify-content:center;
  min-width:20px; height:20px; padding:0 6px; font-size:11px; font-weight:600;
  border-radius:10px; background:var(--blue); color:#fff; font-family:var(--font-mono); }
```

---

## §7 Toolbar & Filter Pattern

Filter + toolbar now combined. **Two-row layout**:

```
Row 1: [search input 260px×36px] [select filter] [Query btn] [Reset btn]
Row 2: [Add button (e.g. "+ 新增物料")] — left-aligned, only on list pages
```

```html
<div class="toolbar">
  <div style="display:flex;gap:8px;align-items:center;flex-wrap:wrap;">
    <input class="search-input" placeholder="搜索...">
    <div class="form-select">全部类型</div>
    <div class="btn btn-primary">查询</div>
    <div class="btn btn-default">重置</div>
  </div>
</div>
<!-- For pages with add functionality: -->
<div style="padding:0 20px 0;">
  <div class="btn btn-primary">+ 新增</div>
</div>
```

```css
.toolbar { display:flex; align-items:center; justify-content:space-between;
  padding:16px 20px; border-bottom:1px solid var(--N050); gap:12px; }
.search-input { padding:6px 14px; border:1px solid var(--N070);
  border-radius:6px; font-size:14px; font-family:var(--font);
  width:260px; height:36px; color:var(--N130); outline:none; }
.form-select { padding:6px 30px 6px 10px; border:1px solid var(--N070);
  border-radius:6px; font-size:14px; font-family:var(--font);
  height:36px; background:var(--N000); color:var(--N130);
  appearance:none; cursor:default;
  background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 24 24' fill='none' stroke='%238C8C8C' stroke-width='2'%3E%3Cpath d='M6 9l6 6 6-6'/%3E%3C/svg%3E");
  background-repeat:no-repeat; background-position:right 10px center; }
```

---

## §8 Inputs & Buttons

### Inputs

```css
.form-input { width:100%; padding:6px 12px; border:1px solid var(--N070);
  border-radius:6px; font-size:13px; font-family:var(--font);
  height:36px; color:var(--N130); outline:none; }
.form-input:focus { border-color:var(--blue); box-shadow:0 0 0 2px rgba(22,119,255,0.1); }
```

### Buttons (Ant Design style)

```css
.btn { display:inline-flex; align-items:center; gap:6px;
  padding:6px 20px; font-size:14px; font-family:var(--font);
  border-radius:6px; cursor:pointer; border:1px solid transparent;
  font-weight:400; transition:all 0.15s; white-space:nowrap; height:36px; }
.btn:active { transform:scale(.96); filter:brightness(.95); }

.btn-primary  { background:var(--blue); color:#fff; border-color:var(--blue); }
.btn-primary:hover { background:var(--blue-hover); }
.btn-primary:active { background:var(--blue-active); }
.btn-default  { background:var(--N000); color:var(--N130); border-color:var(--N070);
                box-shadow:0 1px 2px rgba(0,0,0,0.02); }
.btn-default:hover { color:var(--blue); border-color:var(--blue); }
.btn-text     { background:transparent; color:var(--blue); border-color:transparent;
                padding:5px 8px; }
.btn-text:hover { background:var(--blue-light); }
.btn-danger   { background:var(--N000); color:var(--red); border-color:var(--red); }
.btn-danger:hover { background:var(--red-light); }
.btn-sm       { padding:3px 10px; font-size:13px; height:28px; }
```

---

## §9 Table



---

## §10 Rail Layout

```css
.rails { display:flex; flex-direction:column; gap:48px; }
.rail { background:rgba(255,255,255,0.6); border-radius:var(--radius);
  padding:28px 24px; border:1px dashed var(--N070); position:relative; }
.rail-label { font-size:12px; font-weight:600; color:var(--N090);
  text-transform:uppercase; letter-spacing:1px; margin-bottom:32px;
  padding:4px 12px; background:var(--N000); border-radius:var(--radius-sm);
  display:inline-block; border:1px solid var(--N060); }
.rail-windows { display:flex; flex-direction:column; gap:36px;
  align-items:flex-start; padding-left:24px; padding-top:12px; position:relative; }
```

## §11 Window Row & Description Panel

```css
.window-row { display:flex; align-items:flex-start; gap:56px; }
.window-col { display:flex; flex-direction:column; align-items:center; flex-shrink:0; }
.window-desc { padding-top:36px; max-width:280px; flex-shrink:0; }
.window-desc-id { font-size:12px; font-weight:600; color:var(--blue);
  font-family:var(--font-mono); margin-bottom:8px; padding:2px 10px;
  background:var(--blue-light); border-radius:var(--radius-sm);
  display:inline-block; border:1px solid var(--colorPrimaryBorder); }
.window-desc-title { font-size:15px; font-weight:600; color:var(--N130); margin-bottom:8px; }
.window-desc ul { list-style:none; padding:0; margin:0; }
.window-desc ul li { font-size:13px; color:var(--N100); line-height:1.8;
  padding-left:12px; position:relative; }
.window-desc ul li::before { content:'·'; position:absolute; left:0;
  color:var(--N090); font-weight:600; }
```

## §12 Vertical Connector

```css
.v-connector { display:flex; flex-direction:column; align-items:center;
  padding:8px 0; position:relative; }
.v-connector-line { width:2px; height:32px; background:var(--N080); position:relative; }
.v-connector-line::after { content:''; position:absolute; bottom:-5px; left:-4px;
  border-top:8px solid var(--N080); border-left:5px solid transparent;
  border-right:5px solid transparent; }
.v-connector-label { font-size:12px; color:var(--N090); background:var(--N000);
  padding:3px 10px; border-radius:var(--radius-sm); white-space:nowrap;
  border:1px solid var(--N060); margin:4px 0; }
```

## §13 Button Hotspot Annotation

Hotspot annotations go directly ON interactive buttons inside pages, not floating outside.

```css
.btn-hotspot { position:relative; outline:2px dashed var(--blue); outline-offset:3px; }
.btn-hotspot::after { content:attr(data-hotspot); position:absolute; top:-24px;
  left:50%; transform:translateX(-50%); font-size:11px; color:var(--blue);
  font-family:var(--font-mono); background:var(--blue-light);
  padding:1px 6px; border-radius:var(--radius-sm); white-space:nowrap;
  border:1px solid var(--blue); pointer-events:none; z-index:10; }
```

Usage:
```html
<span class="btn btn-text btn-sm btn-hotspot" data-hotspot="点击 → 入库弹窗">入库</span>
```