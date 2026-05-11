<!-- @toc
  L1-5    Mode condition header
  L7-25   Google Fonts preconnect
  L27-62  HUD Panel CSS (sticky card)
  L64-78  Modal / Popconfirm / Toast CSS
  L80-90  Workbench layout CSS
  L92-103 Scrollbar + reduced-motion CSS
  L105-119 Screen visibility CSS
  L121-190 HUD Contract (State, Router, log, updateHUD)
  L192-220 Complete JS skeleton
  L222-260 HUD HTML template
  L262-275 Page switching convention (screen.active)
  L277-295 Interactive UI interaction patterns
-->

# Interactive Demo Mode

**Load this file ONLY when mode = Interactive** (用户要求可点击原型 / demo / 可交互)。

---

## Google Fonts Preconnect

Interactive 模式下，在 `<head>` 中添加以下字体引用（在 `<style>` 之前）：

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;600&family=Oswald:wght@500;600;700&family=Noto+Sans+SC:wght@300;400;500;600;700&display=swap" rel="stylesheet">
```

---

## HUD Panel CSS

HUD 面板是一个 `position: sticky` 白色卡片，位于 Workbench 右侧 340px 列中：

```css
.hud {
  position: sticky; top: 48px;
  background: var(--N000); border: 1px solid var(--N040); border-radius: 10px;
  padding: 20px; box-shadow: 0 2px 6px rgba(0,0,0,.04);
  font-size: 12px;
  max-height: calc(100vh - 96px); overflow-y: auto;
}
.hud h4 {
  margin: 0 0 10px; font-size: 11px; font-family: var(--font-mono);
  letter-spacing: .08em; text-transform: uppercase; color: var(--N090);
}
.hud .section { margin-bottom: 18px; }
.hud .section:last-child { margin-bottom: 0; }
.hud .hud-title {
  font-size: 16px; font-weight: 600; font-family: var(--font); margin: 0 0 2px;
}
.hud .hud-sub {
  font-family: var(--font-mono); font-size: 9px; color: var(--N090);
  letter-spacing: .06em; text-transform: uppercase; margin: 0 0 12px;
}

/* KV rows */
.hud .kv {
  display: flex; justify-content: space-between;
  padding: 5px 0; border-bottom: 1px dashed var(--N050);
  font-family: var(--font-mono); font-size: 11px;
}
.hud .kv .key { color: var(--N090); }
.hud .kv .val {
  color: var(--N130); font-weight: 500; max-width: 170px;
  overflow: hidden; text-overflow: ellipsis; white-space: nowrap;
}

/* Quick Jump grid — 5 列等宽方块 */
.hud-step-grid { display: grid; grid-template-columns: repeat(5, 1fr); gap: 4px; }
.hud-step {
  aspect-ratio: 1/1; border: 1px solid var(--N040); border-radius: 2px;
  background: var(--N000); color: var(--N130);
  font-family: var(--font-mono); font-size: 11px; font-weight: 500;
  cursor: pointer; display: flex; align-items: center; justify-content: center;
  transition: all var(--dur-xs) var(--ease-ios-tap);
}
.hud-step:hover { border-color: var(--N130); }
.hud-step.active { background: var(--blue); color: #fff; border-color: var(--blue); }
.hud-step.visited:not(.active) { border-color: var(--blue); color: var(--blue-active); }

/* HUD buttons */
.hud-btn-row { display: flex; gap: 6px; }
.hud-btn {
  flex: 1; height: 32px; border: 1px solid var(--N130); border-radius: 2px;
  background: var(--N000); color: var(--N130); font-size: 12px; font-weight: 500;
  cursor: pointer; transition: all var(--dur-xs) var(--ease-ios-tap);
  font-family: var(--font);
}
.hud-btn:hover { background: var(--N130); color: #fff; }
.hud-btn.primary { background: var(--N130); color: #fff; }
.hud-btn.accent { background: var(--blue); color: #fff; border-color: var(--blue); }
.hud-btn.accent:hover { background: var(--blue-active); border-color: var(--blue-active); }

/* Event log */
.hud-log {
  max-height: 140px; overflow-y: auto;
  font-family: var(--font-mono); font-size: 10px; line-height: 1.5;
  background: var(--N030); padding: 8px 10px; border-radius: 4px;
}
.hud-log .line { border-bottom: 1px dashed var(--N040); padding: 2px 0; }
.hud-log .line .t { color: var(--N090); margin-right: 6px; }
.hud-log .line .a { color: var(--blue-active); }
```

---

## Modal / Popconfirm / Toast CSS

### Modal Overlay

覆盖在 `.ad-content` 上方，居中弹出，带 backdrop blur：

```css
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
.modal-hdr {
  padding: 16px 24px; border-bottom: 1px solid var(--N050);
  display: flex; align-items: center; justify-content: space-between;
}
.modal-hdr h3 { font-size: 16px; font-weight: 600; margin: 0; }
.modal-close {
  width: 28px; height: 28px; display: flex; align-items: center; justify-content: center;
  border: none; background: none; cursor: pointer;
  font-size: 18px; color: var(--N090); border-radius: 4px;
  font-family: var(--font);
}
.modal-close:hover { background: var(--N030); }
.modal-body { padding: 24px; }
.modal-ftr {
  padding: 12px 24px; border-top: 1px solid var(--N050);
  display: flex; justify-content: flex-end; gap: 8px;
}
```

### Popconfirm

相同的 overlay 模式，更小的居中卡片：

```css
.popconfirm {
  position: absolute; inset: 0;
  background: rgba(20,21,26,.32);
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  display: flex; align-items: center; justify-content: center; z-index: 100;
  opacity: 0; pointer-events: none;
  transition: opacity var(--dur-s) var(--ease-ios);
}
.popconfirm.open { opacity: 1; pointer-events: auto; }
.pc-box {
  background: var(--N000); border-radius: 8px;
  box-shadow: 0 12px 40px rgba(12,18,28,.18);
  width: 460px; padding: 32px 28px; text-align: center;
  transform: scale(.92);
  transition: transform var(--dur-s) var(--ease-ios);
}
.popconfirm.open .pc-box { transform: scale(1); }
```

### Toast Notification

固定在 `.ad-content` 右上角，右侧滑入：

```css
.toast {
  position: absolute; top: 12px; right: 16px; z-index: 200;
  background: var(--N000); padding: 11px 18px; border-radius: 4px;
  box-shadow: 0 8px 24px rgba(12,18,28,.12);
  font-size: 13px; display: flex; align-items: center; gap: 10px;
  opacity: 0; transform: translateX(20px);
  transition: all var(--dur-s) var(--ease-ios);
  border-left: 3px solid var(--green); pointer-events: none;
}
.toast.show { opacity: 1; transform: translateX(0); }
.toast.success { border-left-color: var(--green); }
.toast.info    { border-left-color: var(--blue); }
.toast.error   { border-left-color: var(--red); }
```

---

## Workbench Layout

Interactive 模式使用 Workbench 双栏布局取代 FlowCanvas 的单栏 Canvas：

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

## Scrollbar & Reduced Motion

```css
::-webkit-scrollbar { width: 5px; }
::-webkit-scrollbar-track { background: transparent; }
::-webkit-scrollbar-thumb { background: var(--N040); border-radius: 999px; }

@media (prefers-reduced-motion: reduce) {
  .modal-overlay, .toast, .popconfirm, .modal {
    animation-duration: 1ms !important;
    transition-duration: 1ms !important;
  }
}
```

---

## Convention: Screen Visibility (PC 端)

PC 端 Interactive 模式使用 **同一 browser-shell 内切换 `.screen`**，不做 push/pop 动画（PC 后台不是导航栈模型）：

```css
.screen { display: none; }
.screen.active { display: flex; flex-direction: column; flex: 1; overflow: hidden; }
```

---

## HUD Contract

### State Object

Single `State` object = source of truth. All UI reads from State; all mutations write to State then call `updateHUD()`.

### Complete JS Skeleton

Copy into `<script>` tag, adapt `FLOW` array and `State` fields per feature:

```js
// ── Config ─────────────────────────────────────────────
const FLOW = ['p0', 'p1', 'p2']; // screen IDs in planning table order
const URL_MAP = { p0: '/path/a', p1: '/path/b', p2: '/path/c' };
const LABEL_MAP = { p0: 'P0 · Name', p1: 'P1 · Name', p2: 'P2 · Name' };

const State = {
  currentScreen: null,
  visited: new Set(),
  // domain fields e.g.: userCount: 47, editingUser: null
};

// ── Router ──────────────────────────────────────────────
const Router = {
  go(id) {
    document.querySelectorAll('.screen').forEach(el => el.classList.remove('active'));
    const t = document.getElementById(id);
    if (t) t.classList.add('active');
    State.currentScreen = id;
    State.visited.add(id);

    // Update browser URL bar
    const urlEl = document.getElementById('browser-url');
    if (urlEl) urlEl.textContent = URL_MAP[id] || '/';

    // Update sidebar active state
    document.querySelectorAll('.ad-sidebar-item').forEach(b => b.classList.remove('active'));
    const btn = document.querySelector(`.ad-sidebar-item[data-nav="${SIDEBAR_MAP[id]}"]`);
    if (btn) btn.classList.add('active');

    updateHUD();
    log('NAV', id);
  }
};

// ── Overlay helpers ─────────────────────────────────────
function openModal(id) { document.getElementById(id)?.classList.add('open'); log('MODAL', id); }
function closeModal(id) { document.getElementById(id)?.classList.remove('open'); }

function showToast(msg, type = 'success') {
  const el = document.getElementById('toast');
  if (!el) return;
  const icon = el.querySelector('.toast-icon');
  icon.textContent = type === 'error' ? '✕' : type === 'info' ? 'ℹ' : '✓';
  el.className = `toast show ${type}`;
  el.querySelector('.toast-msg').textContent = msg;
  log('TOAST', msg.slice(0, 25));
  setTimeout(() => el.classList.remove('show'), 2800);
}

// ── HUD ─────────────────────────────────────────────────
function updateHUD() {
  const screenEl = document.getElementById('hud-screen');
  if (screenEl) screenEl.textContent = LABEL_MAP[State.currentScreen] || State.currentScreen || '—';

  const stepEl = document.getElementById('hud-step-label');
  if (stepEl) stepEl.textContent = (FLOW.indexOf(State.currentScreen) + 1) + ' / ' + FLOW.length;

  // Quick jump grid
  const grid = document.getElementById('hud-steps');
  if (grid) grid.innerHTML = FLOW.map(id => `
    <div class="hud-step ${State.currentScreen===id?'active':State.visited.has(id)?'visited':''}"
         onclick="Router.go('${id}')">${id.toUpperCase()}</div>
  `).join('');

  // Domain state fields — update each manually per feature
  const fields = document.getElementById('hud-fields');
  if (fields) fields.innerHTML = Object.entries(State)
    .filter(([k]) => !['currentScreen','visited'].includes(k))
    .map(([k,v]) => `<div class="kv"><span class="key">${k}</span><span class="val">${JSON.stringify(v)}</span></div>`)
    .join('');
}

// ── Log ──────────────────────────────────────────────────
const _logs = [];
function log(tag, msg) {
  const t = new Date().toTimeString().slice(0, 8);
  _logs.unshift({ t, tag: tag.toUpperCase().slice(0, 10), msg: String(msg).slice(0, 30) });
  if (_logs.length > 30) _logs.pop();
  const el = document.getElementById('hud-log');
  if (el) el.innerHTML = _logs.map(l =>
    `<div class="line"><span class="t">${l.t}</span><span class="a">${l.tag}</span> ${l.msg}</div>`
  ).join('');
}

// ── Init ─────────────────────────────────────────────────
document.addEventListener('DOMContentLoaded', () => Router.go(FLOW[0]));
```

### SIDEBAR_MAP Convention

每屏需定义对应的 sidebar nav key：

```js
const SIDEBAR_MAP = { p0: 'users', p1: 'users', p4: 'roles' };
```

---

## HUD HTML Template

```html
<div class="hud" id="hud">
  <!-- Title -->
  <div class="section">
    <div class="hud-title">功能名称</div>
    <div class="hud-sub">INTERACTIVE · ANT DESIGN 5 · PC DESKTOP</div>
  </div>

  <!-- Current -->
  <div class="section">
    <h4>Current</h4>
    <div class="kv"><span class="key">Screen</span><span class="val" id="hud-screen">—</span></div>
    <div class="kv"><span class="key">Step</span><span class="val" id="hud-step-label">—</span></div>
    <div class="kv"><span class="key">Module</span><span class="val" id="hud-module">—</span></div>
  </div>

  <!-- State -->
  <div class="section">
    <h4>State</h4>
    <div id="hud-fields">
      <!-- Per-feature KV rows inserted by updateHUD() -->
    </div>
  </div>

  <!-- Quick Jump -->
  <div class="section">
    <h4>Quick Jump</h4>
    <div class="hud-step-grid" id="hud-steps"></div>
  </div>

  <!-- Controls -->
  <div class="section">
    <h4>Controls</h4>
    <div class="hud-btn-row" style="margin-bottom:6px">
      <button class="hud-btn" onclick="Router.go(FLOW[Math.max(0,FLOW.indexOf(State.currentScreen)-1)])">← 返回</button>
      <button class="hud-btn primary" onclick="Router.go(FLOW[Math.min(FLOW.length-1,FLOW.indexOf(State.currentScreen)+1)])">下一步 →</button>
    </div>
    <div class="hud-btn-row">
      <button class="hud-btn" onclick="/* resetAll() */">↻ 重置</button>
    </div>
  </div>

  <!-- Event Log -->
  <div class="section">
    <h4>Event Log</h4>
    <div class="hud-log" id="hud-log">
      <div class="line"><span class="t">—:—:—</span><span class="a">INIT</span> Demo ready</div>
    </div>
  </div>
</div>
```

---

## Interactive UI Patterns

### 按钮反馈

所有可交互按钮必须有 `cursor: pointer`、hover 样式和 `:active` 缩放反馈：

```css
.btn { cursor: pointer; }
.btn:active { transform: scale(.96); filter: brightness(.95); }
```

### Modal / Popconfirm 打开方式

```js
openModal('modal-add-user');   // 显示新增表单
openModal('modal-edit-user');  // 显示编辑表单（需先填充数据）
openModal('pc-delete');        // 显示删除确认（需先设置 del-name/del-user）
```

关闭时自动清除关联状态。

### Toast 使用方式

```js
showToast('操作成功', 'success');
showToast('请填写必填字段', 'error');
showToast('查询完成，共 47 条结果', 'info');
```

### Router.go() vs 侧边栏点击

两者都应调用 `Router.go(id)` — 它统一处理 screen 切换、URL 栏更新和侧边栏选中态。

### 署名

每页左上角固定署名：

```html
<div class="signature" style="position:fixed;top:16px;left:20px;z-index:200;
  font-family:var(--font-mono);font-size:11px;letter-spacing:.08em;
  color:rgba(20,21,26,.45);pointer-events:none;user-select:none;">
  ✦ @StewieY
</div>
```