# 输入框容器与组合 (Input Container & Group)

> **强制规则**: 输入框容器 `.input_container` 使用 flex 布局，高度 `24px`，gap `8px`。输入组 `.input-wrap` 用于组合输入框和附加元素（单位、下拉等）。聚焦态 border 固定 `#1890ff`。

## 禁止事项

- ❌ 禁止容器高度使用非 `24px`
- ❌ 禁止聚焦 border 使用非 `#1890ff`
- ❌ 禁止 border-radius 使用非 `2px`
- ❌ 禁止 input 字号使用非 `12px`

## 一、独立输入框 (.input)

<details><summary>📋 模板 - 独立输入框CSS</summary>

```css
/* 标准输入框 */
.input {
  -moz-appearance: textfield;
  border: 1px solid #d9d9d9;
  border-radius: 2px;
  box-shadow: none;
  box-sizing: border-box;
  color: #333;
  font-family: Microsoft YaHei;
  font-size: 12px;
  height: 24px;
  padding: 0 8px;
  user-select: text;
  width: 100%;
}

/* 聚焦态 */
.input:focus {
  border-color: #1890ff;
  color: #333;
  outline: 0;
}
```

</details>

## 二、输入框容器 (.input_container)

<details><summary>📋 模板 - 输入框容器CSS</summary>

```css
/* 带图标的输入框容器 */
.input_container {
  display: flex;
  height: 24px;
  align-items: center;
  background-color: var(--bg-color-input);    /* Light: #fff, Dark: #4e4e4e */
  border: 1px solid #d1d1d1;
  border-radius: 2px;
  gap: 8px;
  padding: 0 8px;
  position: relative;
}

/* 聚焦态 */
.input_container:focus {
  border-color: #1890ff;
  color: #333;
  outline: 0;
}
```

</details>

## 三、输入组 (.input-wrap)

<details><summary>📋 模板 - 输入组CSS</summary>

```css
/* 输入组容器 - 用于组合输入框+单位/下拉 */
.input-wrap {
  display: flex;
  height: 22px;
  line-height: 20px;
  min-width: 150px;
}

/* 输入组内的 input */
.input-wrap > input {
  flex-shrink: 1;
  flex-grow: 1;
  min-width: 60px;
  max-width: 128px;
}

/* 输入组相邻元素：去除共享边圆角 */
.input-wrap > :not(:first-child) {
  border-bottom-left-radius: 0 !important;
  border-top-left-radius: 0 !important;
}
.input-wrap > :not(:last-child) {
  border-bottom-right-radius: 0 !important;
  border-top-right-radius: 0 !important;
}
```

### 附加元素 (.input-addon)

```css
.input-addon {
  background-color: #f1f1f1;
  border: 1px solid #d9d9d9;
  border-left: none;
  border-radius: 2px;
  color: #bfbfbf;
  flex-shrink: 0;
  padding: 0 10px;
  text-align: center;
  display: inline-block;
  height: 24px;
}
```

</details>

## 四、过滤下拉列表 (.input_filter_drop_list)

<details><summary>📋 模板 - 过滤下拉列表CSS</summary>

```css
.input_filter_drop_list {
  border: 1px solid #d1d1d1;
  border-radius: 5px;
  box-shadow: -1px 3px 6px #d1d1d1;
  list-style: none;
  margin: 0;
  min-height: 30px;
  overflow: auto;
  padding: 0;
}

.input_filter_drop_list > li {
  padding: 10px;
  white-space: nowrap;
}

.input_filter_drop_list > li:hover {
  background: #dadce0;
  cursor: pointer;
}
```

</details>

## 五、输入框包装器 (.input-wrapper-line)

<details><summary>📋 模板 - 输入框包装器CSS</summary>

```css
/* 属性行中的输入框包装器 */
.input-wrapper-line {
  height: 24px;
  overflow-x: hidden;
  overflow-y: hidden;
}

/* 带清除按钮的输入框包装器 */
.input-wrap_ {
  box-sizing: border-box;
  position: relative;
  width: 100%;
}
```

</details>

## 六、CSS变量

| 变量 | Light | Dark |
|------|-------|------|
| `--bg-color-input` | `#fff` | `#4e4e4e` |
| `--bg-color-hover-input` | `#fff` | `#2e2e2e` |
| `--bg-color-focus-input` | `#fff` | `#2e2e2e` |
| `--bg-color-disabled-input` | `#f1f1f1` | `#2e2e2e` |
| `--border-color-input` | `#d9d9d9` | `#222` |
| `--border-color-hover-input` | `#1890ff` | `#1890ff` |
| `--border-color-focus-input` | `#1890ff` | `#a2d2fd` |
| `--border-color-disabled-input` | `#d9d9d9` | `#222` |

## 模板

### 基础输入框

<details><summary>📋 模板 - 基础输入框HTML</summary>

```html
<input class="input" type="text" placeholder="请输入">
```

</details>

### 带单位输入组

<details><summary>📋 模板 - 带单位输入组HTML</summary>

```html
<div class="input-wrap">
  <input class="input" type="text" value="100">
  <span class="input-addon">mil</span>
</div>
```

</details>

### 带图标输入框容器

<details><summary>📋 模板 - 带图标输入框容器HTML</summary>

```html
<div class="input_container">
  <svg class="icon" width="16" height="16"><!-- 搜索图标 --></svg>
  <input class="input_0IVQb" type="text" placeholder="搜索..." style="border:none;background:transparent;">
</div>
```

</details>

### 过滤下拉输入

<details><summary>📋 模板 - 过滤下拉输入HTML</summary>

```html
<div class="input-wrap_-K8At">
  <input class="input_filter_input" type="text" placeholder="输入筛选...">
  <span class="input_filter_icon">×</span>
</div>
<ul class="input_filter_drop_list">
  <li>选项1</li>
  <li>选项2</li>
</ul>
```

</details>
