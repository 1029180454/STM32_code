# 分段控制器 (SwitchBar / Segmented Control)

> **强制规则**: 分段控制器使用 `.switch-bar` 结构，高度固定 `24px`，选中态 `background:#e6f7ff; color:#1890ff`。不得使用 Ant Design Segmented 或 Radio.Group 样式。

## 禁止事项

- ❌ 禁止使用非 `24px` 高度
- ❌ 禁止选中态使用非 `#e6f7ff` 背景
- ❌ 禁止圆角使用非 `2px` 值
- ❌ 禁止使用按钮组模拟分段控制（必须用 `.switch-bar` 结构）

## 整体结构

```html
<div class="switch-bar">
  <a class="selected">选项1</a>
  <a>选项2</a>
  <a>选项3</a>
</div>
```

## 容器 (.switch-bar)

<details><summary>📋 模板 - 容器CSS</summary>

```css
display: inline-flex;
height: 24px;
line-height: 24px;
```

</details>

## 分段项

<details><summary>📋 模板 - 分段项CSS</summary>

```css
/* 通用项 */
border: 1px solid #d9d9d9;
border-right: 1px solid transparent;    /* 中间项无右边框 */
box-sizing: border-box;
cursor: pointer;
height: 100%;
min-width: 72px;
padding: 0 8px;
text-align: center;
white-space: nowrap;
```

### 首项

```css
.switch-bar a:first-child {
  border-radius: 2px 0 0 2px;
  border-right: initial;
}
```

### 末项

```css
.switch-bar a:last-child {
  margin-right: -1px;
  border-right: 1px solid #d9d9d9 !important;
}
```

</details>

### 选中态 (.selected)

<details><summary>📋 模板 - 选中态CSS</summary>

```css
background: #e6f7ff;
color: #1890ff;
```

</details>

### 禁用态 (.disabled)

<details><summary>📋 模板 - 禁用态CSS</summary>

```css
background: #d9d9d9;
border-color: #d9d9d9;
color: #fff;
cursor: pointer;
```

</details>

## 模板

### 基础二段选择

<details><summary>📋 模板 - 基础二段选择HTML</summary>

```html
<div class="switch-bar">
  <a class="selected">原理图</a>
  <a>PCB</a>
</div>
```

</details>

### 三段选择

<details><summary>📋 模板 - 三段选择HTML</summary>

```html
<div class="switch-bar">
  <a class="selected">全部</a>
  <a>未使用</a>
  <a>已使用</a>
</div>
```

</details>

### 带禁用项

<details><summary>📋 模板 - 带禁用项HTML</summary>

```html
<div class="switch-bar">
  <a class="selected">自动</a>
  <a>手动</a>
  <a class="disabled">高级</a>
</div>
```

</details>
