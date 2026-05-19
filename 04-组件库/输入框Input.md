# 输入框与表单 (Input & Form)

> **强制规则**: 输入框高度固定 `24px`，圆角 `2px`，边框 `#d9d9d9`，聚焦边框 `#1890ff` + `box-shadow: 0 0 0 2px rgba(24,144,255,0.2)`。输入框宽度不得小于按钮宽度（`min-width:96px`）。

## 禁止事项

- ❌ 禁止 `border-radius` 使用 `4px`、`6px`（固定 `2px`）
- ❌ 禁止高度使用 `32px`、`36px`（固定 `24px`）
- ❌ 禁止宽度小于按钮宽度（`min-width:96px`，不比按钮窄）
- ❌ 禁止聚焦 `box-shadow` 使用其他颜色（固定 `rgba(24,144,255,0.2)`）
- ❌ 禁止聚焦 `border-color` 使用非 `#1890ff`
- ❌ 禁止禁用背景使用 `#f5f5f5`（固定 `#f1f1f1` Light / `#2e2e2e` Dark）
- ❌ 禁止错误边框色使用 `#ff4d4f`（固定 `#f5222d`）
- ❌ 禁止字号使用 `13px`、`14px`（固定 `12px`）
- ❌ 禁止使用 Ant Design Input 样式

## 标准输入框

<details><summary>📋 模板 - 标准输入框CSS</summary>

```css
/* 类名: .input_LMIeb */
border: 1px solid #d9d9d9;
border-radius: 2px;
height: 24px;
padding: 0 8px;
font-family: "Microsoft YaHei";
font-size: 12px;
color: #333;
background: var(--bg-color-input); /* Light: #fff, Dark: #4e4e4e */
```

### 状态

```css
/* 聚焦 */
border-color: #1890ff;
outline: 0;

/* 悬停 */
border-color: var(--border-color-hover-input); /* Light: #1890ff, Dark: #a2d2fd */

/* 禁用 */
background: var(--bg-color-disabled-input); /* Light: #f1f1f1, Dark: #2e2e2e */
border-color: var(--border-color-disabled-input);
cursor: not-allowed;
```

</details>

## 下拉选择框

<details><summary>📋 模板 - 下拉选择框CSS</summary>

```css
/* 类名: .container_h6Evt */
height: 24px;
border-radius: 2px;
padding: 0 20px 0 4px;
background: var(--bg-color-input);
border: 1px solid var(--border-color-drop-down-menu);
```

### 聚焦态
```css
background: var(--bg-color-focus-input);
border-color: var(--border-color-focus-input); /* #1890ff */
```

### 选项弹出框
```css
box-shadow: 0 0 15px rgba(50,50,50,.3);
z-index: 90000;
```

</details>

## 输入选项列表

<details><summary>📋 模板 - 输入选项列表CSS</summary>

```css
/* 类名: .eda-input-option_nWzmH */
max-height: 192px;
overflow-y: auto;
```

### 选项项
```css
height: 24px;
line-height: 24px;
padding-left: 8px;

/* 选中 */
background: var(--bg-color-selected-drop-down-menuItem);
color: var(--font-color-selected-drop-down-menuItem);
```

### 高亮匹配
```css
background: var(--common-bg-color-highLight-item); /* Light: #ff0, Dark: #06c */
```

</details>

## 清除按钮

<details><summary>📋 模板 - 清除按钮CSS</summary>

```css
/* 类名: .clear-input-circle */
width: 12px;
height: 12px;
position: absolute;
right: 22px;
top: 5px;
background-size: 100% 100%;
cursor: pointer;
display: none; /* 有内容时显示 */
padding-left: 8px;
```

</details>

## 表单内输入框

<details><summary>📋 模板 - 表单内输入框CSS</summary>

```css
height: 28px;
flex: 1;
```

</details>

## 搜索框 (顶部栏)

<details><summary>📋 模板 - 搜索框CSS</summary>

```css
background: var(--bg-color-top-search); /* Light: #58f, Dark: #404040 */
color: white;
/* 内部半透明背景 */
background: hsla(0,0%,100%,.3);
```

</details>

## 颜色选择器

<details><summary>📋 模板 - 颜色选择器CSS</summary>

```css
width: 57px;
display: inline-flex;
/* 内含输入框 */
```

</details>
