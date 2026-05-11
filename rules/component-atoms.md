<!-- @toc
  L1-20   §1 Tags (.tag variants)
  L22-46  §2 Pagination (.pagination, .page-btn)
  L48-65  §3 Steps (.steps, .step)
  L67-80  §4 Alert (.alert variants)
  L82-90  §5 Form (.form, .form-item)
  L92-100 §6 Desc list (.desc-list, .desc-item)
  L102-140 §7 Placeholder, Empty, Notification, Hotspot (btn-hotspot), Utility atoms
-->

# PC Wireframe Component Atoms

Utility CSS atoms for tags, pagination, steps, alerts, forms, desc lists, and L3 special atoms. Load when Recipe step 3 needs these smaller component patterns.

---

## §1 Tags

```css
.tag { display:inline-block; padding:3px 10px; border-radius:var(--radius-sm);
  font-size:12px; border:1px solid; font-weight:400; }
.tag-blue   { background:var(--blue-light);   color:var(--blue);   border-color:#91CAFF; }
.tag-green  { background:var(--green-light);  color:var(--green);  border-color:#B7EB8F; }
.tag-orange { background:var(--orange-light); color:var(--orange); border-color:#FFD591; }
.tag-red    { background:var(--red-light);    color:var(--red);    border-color:#FFA39E; }
```

---

## §2 Pagination

```css
.pagination { display:flex; align-items:center; justify-content:flex-end;
  gap:10px; padding:14px 20px; border-top:1px solid var(--N050);
  font-size:13px; color:var(--N100); }
.pagination .page-btn { width:32px; height:32px; display:flex;
  align-items:center; justify-content:center;
  border:1px solid var(--N070); border-radius:var(--radius-sm);
  background:var(--N000); cursor:default; font-size:13px; color:var(--N130); }
.pagination .page-btn.active { border-color:var(--blue); color:var(--blue); font-weight:500; }
```

---

## §3 Steps

```css
.steps { display:flex; align-items:center; }
.step  { display:flex; align-items:center; flex:1; }
.step:last-child { flex:none; }
.step-ico { width:28px; height:28px; border-radius:50%;
  border:1.5px solid var(--N070); background:#fff;
  display:flex; align-items:center; justify-content:center;
  font-size:12px; font-weight:500; color:var(--N090); flex-shrink:0; }
.step.done .step-ico { background:var(--green); border-color:var(--green); color:#fff; }
.step.cur  .step-ico { border-color:var(--blue); color:var(--blue); }
.step-lbl { margin-left:8px; font-size:13px; font-weight:500;
  color:var(--N090); white-space:nowrap; }
.step.done .step-lbl { color:var(--N100); }
.step.cur  .step-lbl { color:var(--blue); }
.step-line { flex:1; height:1px; margin:0 10px; background:var(--N050); }
.step.done .step-line { background:var(--green); }
```

---

## §4 Alert

```css
.alert { display:flex; align-items:flex-start; gap:10px;
  padding:10px 16px; border-radius:var(--radius);
  border:1px solid; font-size:13px; line-height:1.6; }
.alert-info { background:var(--blue-light);  border-color:#91CAFF; color:#0064C8; }
.alert-ok   { background:var(--green-light); border-color:#B7EB8F; color:#237804; }
.alert-warn { background:#FFFBE6;            border-color:#FFD591; color:#874D00; }
.alert-err  { background:var(--red-light);   border-color:#FFA39E; color:#820014; }
```

---

## §5 Form

```css
.form { display:flex; flex-direction:column; gap:18px; }
.form-item { margin-bottom:16px; }
.form-item:last-child { margin-bottom:0; }
.form-label { display:block; font-size:13px; color:var(--N100);
  margin-bottom:6px; font-weight:400; }
.form-label .required { color:var(--red); margin-right:4px; }
```

---

## §6 Desc List

```css
.desc-list { display:flex; flex-direction:column; gap:12px; }
.desc-item { display:flex; }
.desc-label { width:120px; color:var(--N090); font-size:13px; flex-shrink:0; }
.desc-value { color:var(--N130); font-size:14px; font-weight:500; }
```

---

## §7 Placeholder, Empty, Notification, Hotspot, L3 Atoms

### Placeholder

```css
.ph { background:repeating-linear-gradient(135deg,#EEEEEE 0 6px,#F8F8F8 6px 12px);
  border:1px solid var(--colorBorder); border-radius:var(--borderRadiusSM);
  display:flex; align-items:center; justify-content:center;
  font-family:var(--font-mono); font-size:11px; color:var(--N090); }
```

### Empty State

```css
.ant-empty { display:flex; flex-direction:column; align-items:center;
  gap:12px; padding:40px 24px; color:var(--colorTextDescription); font-size:14px; }
```

### Notification Toast

```css
.notification { position:fixed; top:24px; right:24px; padding:12px 20px;
  background:var(--N000); border-radius:var(--radius);
  box-shadow:var(--shadow); font-size:13px;
  display:flex; align-items:center; gap:10px; z-index:2000; }
.notification.success { border-left:3px solid var(--green); }
.notification.info    { border-left:3px solid var(--blue); }
.notification.error   { border-left:3px solid var(--red); }
```

### Hotspot (Button Annotation)

Hotspot annotations go directly ON interactive buttons — dashed outline + label above.

```css
.btn-hotspot { position:relative; outline:2px dashed var(--blue); outline-offset:3px;
  border-radius:4px; }
.btn-hotspot::after { content:attr(data-hotspot); position:absolute; top:-24px;
  left:50%; transform:translateX(-50%); font-size:11px; color:var(--blue);
  font-family:var(--font-mono); background:var(--blue-light);
  padding:1px 6px; border-radius:var(--radius-sm); white-space:nowrap;
  border:1px solid var(--blue); pointer-events:none; z-index:10; }
```

Usage:
```html
<span class="btn btn-text btn-sm btn-hotspot" data-hotspot="点击 → 入库弹窗">入库</span>
<div class="btn btn-primary btn-hotspot" data-hotspot="点击 → 新增弹窗">+ 新增物料</div>
```

### Utility Atoms

```css
.num-badge { display:inline-flex; align-items:center; justify-content:center;
  min-width:20px; height:20px; padding:0 6px; font-size:11px; font-weight:600;
  border-radius:10px; background:var(--blue); color:#fff; font-family:var(--font-mono); }
```