---
name: pc-wireframe-flow
description: >
  Design and deliver mid-fidelity PC desktop wireframe flows or clickable interactive prototypes as
  single self-contained HTML files, strictly following Ant Design 5.x specifications. Outputs a
  warm-toned dot-grid canvas with 1440px browser window mockups arranged in vertical rails, each
  screen paired with a right-side description panel, connected by dashed arrows with action labels.
  Also produces interactive demos using a Workbench two-column layout (Stage + sticky HUD card panel),
  with iOS spring motion curves, Modal/Popconfirm scale animations, Toast slide-in notifications,
  backdrop-blur overlays, and slim scrollbars.
  Always use this skill — even for casual phrasings like "帮我画个后台页面", "设计一下这个功能",
  "做个流程图", "antd风格" — whenever the request involves: 画PC端线框稿, 做后台流程, B端流程图,
  企业系统设计, 中保真原型, design a PC feature flow, draw a backend/admin management page,
  admin dashboard flow, clickable PC demo, 可交互PC demo, ant design page, enterprise UI,
  管理后台, B端, 后台系统, 交互原型. When ambiguous between mobile and PC, default to this skill
  for any enterprise/B-side/admin/management context.
  For large PRDs with > 6 screens, this skill automatically uses Progressive Delivery mode —
  splitting output into multiple turns (one rail per turn) to avoid context overflow.
  Do NOT use for mobile/iOS flows or Figma hi-fi specs.
---

# PC Wireframe Flow

Produces a mid-fidelity wireframe HTML document from a PRD/spec. Strictly follows Ant Design 5.x
design language for enterprise/B-side products.

---

## Mode Detection

Detect the user's intent BEFORE starting the Recipe:

```
IF user mentions "demo" OR "可交互" OR "能点" OR "原型" OR "交互原型"
  → mode = Interactive (full flow canvas + HUD/State/Router)
ELSE IF user mentions "流程" OR "flow" OR "多个页面" OR PRD contains ≥ 2 steps
  → mode = FlowCanvas
ELSE
  → mode = SinglePage (one WindowFrame, skip rails/arrows)
```

**Progressive Delivery 自动升级（FlowCanvas / Interactive 专属）：**
```
完成 Step 1 规划表后，统计 Screen 总数：
  Screen 数 ≤ 6  → 正常模式（一次性输出）
  Screen 数 > 6  → Progressive 模式（自动升级，分 Rail 多轮交付）
```

| Mode | Behavior |
|------|----------|
| **SinglePage** | One `.browser-window` frame. Skip rails, arrows, desc panels. |
| **FlowCanvas** | Full Recipe 一次性输出：2–5 rails, vertical connectors, desc panels. |
| **Progressive** | 分轮交付：Turn 1 = Shell + Rail 01，后续每轮 1 Rail，最终轮收尾完整文件。 |
| **Interactive** | FlowCanvas/Progressive + load `rules/interactive-mode.md` for HUD. |

When ambiguous ("帮我画个XX"), ask one clarifying question before starting.

---

## File Index

| When to load | File | Contains |
|--------------|------|----------|
| Every output | `rules/component-css.md` §1 | `:root` CSS tokens — 唯一 token 来源，copy verbatim |
| Recipe Step 3 | `rules/component-css.md` §2–11 | Layout patterns (window, sider, cards, filter, table) |
| Recipe Step 3 | `rules/component-atoms.md` | Tags, pagination, steps, alert, form, desc, hotspot |
| 遇到设计决策拿不准 | `rules/design-rules.md` | 行为约束（色彩纪律/导航规则/布局顺序/空状态规则）+ AD 规范链接 |
| mode = Interactive | `rules/interactive-mode.md` | HUD CSS + State/Router/JS 完整骨架 |
| 查看完整示例 | `examples/inventory-management-flow.html` | 库存管理系统 · 12 screens · 4 rails |

---

## Recipe

### Step 1 — Parse & Plan

1. Read the user's PRD/spec. Extract: entry points, main workflow, list/detail/form patterns,
   modal/drawer interactions, terminal states (empty, error, success).
2. Assign each screen to one of 6 layout variants:

| Variant | Use when | Load from component-css.md |
|---------|----------|----------------------------|
| `Dashboard` | KPI stats + cards | §6 Stat cards |
| `List+Filter` | Search/filter + table + pagination | §7 Toolbar & Filter, §9 Table, component-atoms.md §2 |
| `Form` | Data entry, create/edit | §8 Inputs & Buttons → component-atoms.md §5 |
| `Detail` | Read-only info display | §6 Desc list → component-atoms.md §6 |
| `Result` | Success/failure terminal page | component-atoms.md §4 Alert |
| `Empty` | No-data state | component-atoms.md §7 Empty |

3. Fill out the planning table (**output this table before continuing**):

```
| ID  | Rail | Name       | Layout Variant | Key Components              |
|-----|------|------------|----------------|-----------------------------|
| P0  | 0    | 系统首页   | Dashboard      | Stat cards, sider           |
| P1  | 1    | 库存列表   | List+Filter    | Table, Filter, Pagination   |
| P2  | 1    | 入库操作   | Form (Modal)   | Form, Select, Notification  |
| ... | ...  | ...        | ...            | ...                         |
```

4. Decompose into 2–5 rails. Plan 1–4 screens per rail, total ≤ 12.

5. **Count total screens and determine delivery mode:**

```
Screen 总数 ≤ 6  → 正常模式（直接进入 Step 2，一次性输出）
Screen 总数 > 6  → Progressive 模式（输出规划表后暂停，等待用户确认）
```

**Progressive 模式下，Step 1 结束时输出以下提示并停止：**

```
📋 规划完成：共 [N] 个页面，[M] 条 Rail。
页面较多，将分 [M+1] 轮交付以避免超时：
  · 第 1 轮：HTML Shell（CSS + 画布框架）+ Rail 01
  · 第 2 轮：Rail 02
  · ...
  · 第 [M+1] 轮：Rail [M]（最终轮，输出完整可用文件）
回复「开始」进入第 1 轮。
```

### Step 2 — Output Shell

1. Read `rules/component-css.md` §1 — copy the full `:root` CSS block into a `<style>` tag.
2. Read `rules/component-css.md` §2–3 for canvas + browser window structure.
3. Write `<!doctype html>` through `<body>`:
   - Dot-grid canvas wrapper (`.canvas`, padding 40px)
   - `@StewieY` signature (in canvas-header right meta)
   - Canvas header (title, meta description, right meta with date)
   - Rail containers (skip for SinglePage mode)
   - **No spec cards footer** (removed — redundant with per-screen desc panels)

4. **FlowCanvas / Interactive（正常模式）**: continue to Step 3 in the same turn.

5. **Progressive 第 1 轮**: After Shell, render **Rail 01** completely, then insert the
   end-of-turn marker and stop:

```html
    <!-- ██ RAIL_01_END · 回复「继续」输出 Rail 02 ██ -->
  </div><!-- /canvas -->
  <!-- ██ FILE_INCOMPLETE · 请勿在浏览器中打开 ██ -->
</body></html>
```

### Step 3 — Render Screens (loop)

For each screen in the planning table:

1. Read the corresponding CSS section from `rules/component-css.md` for the layout variant.
2. Read `rules/design-rules.md` **only when a design decision is unclear** (color choice, spacing, nav state).
3. Compose: **Dark system top bar** (48px, `background:var(--N130)`) > `WindowFrame (§3)` > `Sider (§4)` + `AppMain (§5)` > Layout variant pattern.
4. Each screen gets:
   - `id`: P0..P12
   - `name`: noun phrase in user's language
   - **Right-side description panel** (`.window-desc`): ID badge (`P1 · RAIL 1 · 1/3`), title, bullet list with `·` prefix
   - Realistic data (no lorem ipsum, no 张三/John Doe)

**Progressive 模式 — 每轮结束规则：**

```
当前 Rail 所有 Screen 渲染完毕后：

IF 还有下一条 Rail：
  输出 Rail 之间的间距，插入占位标记，暂停等待用户回复「继续」：
  <!-- ██ RAIL_0N_END · 回复「继续」输出 Rail 0[N+1] ██ -->
  </div><!-- /canvas -->
  <!-- ██ FILE_INCOMPLETE ██ -->
  </body></html>

IF 这是最后一条 Rail：
  正常关闭文件，执行 Step 4 → Step 5，输出最终完整文件。
```

**Progressive 续轮规则（用户回复「继续」后）：**
- 每轮只输出当前 Rail 的 HTML 片段（不重复 `<head>` 和 CSS）
- 用户等待最终轮即可获得包含所有 Rail 的完整可用 HTML 文件

> **提示用户**：最简单的做法是等到最后一轮 — 最终轮会输出完整文件，可直接在浏览器中打开。

### Step 4 — Connect Rails

**Skip for SinglePage mode.**

1. Each rail uses **vertical layout**: one screen per row (`flex-direction: column`), left-aligned.
2. Rail structure:
   ```
   .rail
     .rail-label
     .rail-windows (flex-direction: column, align-items: flex-start, padding-left: 24px, padding-top: 12px, gap: 36px)
       .window-row (flex, gap: 56px)
         .window-col (screen + connector)
           .browser-window (1440px × 738px content + 48px top bar + 38px chrome ≈ 824px total)
           .v-connector (vertical arrow pointing down, optional)
         .window-desc (max-width: 280px, padding-top: 36px)
           .window-desc-id (e.g. "P1 · RAIL 1 · 1/3")
           .window-desc-title
           ul > li (· prefix, 3 bullet points)
   ```
3. Add **vertical connectors** (`.v-connector`) between screens within a rail — downward arrow with Chinese action label ("点击「入库」按钮", "点击「+ 新增物料」按钮").
4. Add at least one `.btn-hotspot` per rail — dashed outline + annotation label directly on interactive buttons **inside** the page.
5. Rail label format: `Rail 0N · 中文标题 · English subtitle`.

### Step 5 — Validate (Checklist)

**Execute the checklist below. Fix ALL violations before declaring output complete.**

---

## Quick Reference

**Most common AI mistakes — check these first:**

1. **Rail structure**: Every screen MUST be inside a `.rail > .rail-windows > .window-row` — never floating outside.
2. **Dark top bar**: Every page starts with the dark system header bar (48px N130 background). Don't skip it.
3. **One screen per row**: Rails use `flex-direction: column`, each `.window-row` contains ONE screen + its desc panel.
4. **Hotspot on buttons**: Annotations go ON the button itself (`outline: 2px dashed var(--blue)`) — not floating outside the page.
5. **Description panels**: Every screen gets a right-side `.window-desc` with ID badge + `·` bullet list (3 items).
6. **Filter layout**: Query+Reset buttons are in the filter row (not a separate card). Add button goes below filter, above table.
7. **Table padding**: Always `padding: 16px 20px` on table container — not zero.


---

## Checklist

### Layout & Structure
- [ ] Browser window: width **1440px**, content height **738px** (total ~810px with chrome + top bar, 16:9)
- [ ] **Dark system top bar** (48px, `background:var(--N130)`, white text with system name) present on every screen
- [ ] Sider (200px) + Header + Content layout present on every non-modal screen
- [ ] Sider: selected state uses `var(--blue-light)` background, active menu item gets left blue border accent
- [ ] Page header: breadcrumb with `font-size:12px` description color, title `font-size:18px` weight 600
- [ ] **Rail layout**: `flex-direction: column`, one screen per row, `align-items: flex-start`, `padding-left: 24px`, `padding-top: 12px`, `gap: 36px`
- [ ] **Window row**: `flex` with `gap: 56px` between browser window and description panel
- [ ] **Right-side description panel** (`.window-desc`, max-width: 280px, padding-top: 36px) for every screen
- [ ] Description panel format: ID badge (`P1 · RAIL 1 · 1/3`) + title + `·` prefix bullet list (3 items)
- [ ] **Vertical connectors** (`.v-connector`) between screens within a rail — downward arrow + action label
- [ ] **Filter bar**: search input (260px × 36px) + select + **Query button** (primary) + **Reset button** (default) in same row
- [ ] **Add button** (e.g. "+ 新增物料") on its own row below filter, left-aligned
- [ ] Table: has `padding: 16px 20px` on all four sides
- [ ] Pagination: right-aligned (`justify-content:flex-end`), page buttons 32px

### Colors & Tokens
- [ ] All CSS uses semantic naming (`--blue`, `--N000`–`--N140`, `--green`, `--red`, `--orange`)
- [ ] `--blue` (#1677FF) used only for: primary button, active sidebar item, links, focus ring, hotspot outline
- [ ] `--red` (#FF4D4F) used only for: destructive button, error tag, delete text button
- [ ] Card borders use `--N060`, card backgrounds `--N000`
- [ ] Primary button: `background: var(--blue); color: #fff`

### Typography
- [ ] Font stack: `PingFang SC` first, system fallbacks
- [ ] Number font: `SF Mono`, `JetBrains Mono`, `Consolas` monospace stack for data columns
- [ ] Max 2 font weights per screen (400 + 600), base body `font-size: 14px`
- [ ] No handwritten/cursive fonts anywhere

### Motion & Interaction
- [ ] Browser window hover: `translateY(-2px)` + enhanced shadow
- [ ] Table row hover uses `--N030` background
- [ ] Button transitions: `all 0.15s` for hover state changes

### Content Quality
- [ ] Every screen has right-side description panel with 3 bullet points (`·` prefix)
- [ ] Every vertical connector has a Chinese user-action label ("点击「入库」按钮", etc.)
- [ ] Every status column uses `<span class="tag tag-*">`, not raw text
- [ ] At least one `.btn-hotspot` per rail (dashed outline + annotation on interactive button **inside** the page)
- [ ] Realistic data (no lorem ipsum, no 张三/John Doe)
- [ ] Tables show ≥ 3 columns + ≥ 3 data rows

### Special Rules
- [ ] Empty state: placeholder illustration + action button (not just text)
- [ ] Result/terminal state: provides ≥ 2 next-step exit buttons
- [ ] `@StewieY` signature: in canvas-header right meta
- [ ] Single self-contained HTML, no external JS deps, no CDN fonts required
- [ ] **All pages within their rail's `rail-windows` div** — no orphan pages outside rails

---

## Reference

`examples/inventory-management-flow.html` — Full worked example demonstrating: 库存管理系统 · 12 screens · 4 rails.
1440px window frame, dark top bar, 200px sider, vertical rail layout, window-row with desc panels,
filter + query/reset + add button pattern, table with 16px 20px padding, v-connector arrows, btn-hotspot annotations.