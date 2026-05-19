# 树形视图 (Tree View)

## 项目树容器

<details><summary>📋 模板 - 项目树容器CSS</summary>

```css
/* 类名: .treeContent */
overflow-y: auto;
overscroll-behavior: contain;
overflow-x: overlay;
scrollbar-width: thin;
width: calc(100% - 30px);
```

</details>

## 树容器 (.tree-container)

<details><summary>📋 模板 - 树容器CSS</summary>

```css
width: 100%;
```

</details>

## 树行 (.tree-rowline)

<details><summary>📋 模板 - 树行CSS</summary>

```css
min-height: 26px;
display: flex;
white-space: nowrap;
word-break: break-all;
position: relative;
cursor: pointer;
font-size: 12px;
```

</details>

## 树内容 (.tree-content)

<details><summary>📋 模板 - 树内容CSS</summary>

```css
padding: 3px 0 3px 3px;
font-size: 12px;
flex: 1;
display: flex;
align-items: center;
justify-content: flex-start;
```

### 树选中态

```css
.tree-content-selected {
  background-color: var(--bg-color-selected-drop-down-menuItem);
  color: var(--font-color-selected-down-menuItem);
}
```

### 树禁用态

```css
.tree-content-disabled {
  color: var(--font-color-disabled-drop-down-menuItem);
  pointer-events: none;
}
```

</details>

## 树标题

<details><summary>📋 模板 - 树标题CSS</summary>

```css
.tree-title {
  padding: 2px;
}
```

</details>

## 图标

<details><summary>📋 模板 - 树图标CSS</summary>

```css
/* 树图标 */
.tree-icon {
  width: 16px;
  height: 16px;
  background-position: 50%;
  background-repeat: no-repeat;
  background-size: 16px 16px;
}

/* 全局树图标着色 */
filter: var(--icon-color-tree);
/* 使用与工具栏相同的 CSS filter 链着色 */
```

### 禁用图标
```css
filter: grayscale(100%);
opacity: 0.6;
```

</details>

## 展开箭头

<details><summary>📋 模板 - 展开箭头CSS</summary>

```css
/* 展开/折叠箭头 */
.tree-expand, .tree-collapse {
  width: 16px;
  height: 16px;
  filter: var(--icon-color-tree);
}

/* CSS 三角形变体 */
border-left: 6px solid transparent;
border-right: 6px solid transparent;
border-top: 6px solid #ccc;
/* 展开: rotate(-90deg) */
/* 折叠: rotate(-45deg) */
```

</details>

## 树标签 (.tree-tag)

<details><summary>📋 模板 - 树标签CSS</summary>

```css
.tree-tag {
  background-color: #ecf5ff;
  border: 1px solid #d9ecff;
  border-radius: 2px;
  color: #409eff;
  display: inline-block;
  font-size: 12px;
  margin: 0 4px;
  padding: 0 4px;
  white-space: nowrap;
}

/* 成功变体 */
.tree-tag-success {
  background-color: #f0f9eb;
  border-color: #e1f3d8;
  color: #67c23a;
}
```

</details>

## 复选框列

<details><summary>📋 模板 - 复选框列CSS</summary>

```css
.left-check {
  width: 13px;
  padding-left: 8px;
}
```

</details>

## 扩展复选框

<details><summary>📋 模板 - 扩展复选框CSS</summary>

```css
.tree-extends-box {
  width: 14px;
  height: 14px;
  border: 1px solid rgba(0,0,0,0.4);
  box-sizing: border-box;
  position: relative;
}

.tree-extends-triangle {
  width: 14px;
  height: 14px;
  box-sizing: border-box;
  position: relative;
}
```

</details>

## 选择区

<details><summary>📋 模板 - 选择区CSS</summary>

```css
.left-choose {
  width: 200px;
  height: calc(100% - 33px);
  margin-right: 10px;
}
```

</details>

## 背景与状态

<details><summary>📋 模板 - 背景与状态CSS</summary>

```css
/* 默认背景 */
background: var(--bg-color-tree); /* Light: #e6f7ff, Dark: #6283a2 */

/* 悬停 */
background: var(--bg-color-hover-tree);
color: var(--font-color-hover-tree); /* Light: #1890ff */

/* 选中 */
background: var(--bg-color-selected-tree);
color: var(--font-color-selected-tree); /* Light: #1890ff */
```

</details>

## 库列表悬停

<details><summary>📋 模板 - 库列表悬停CSS</summary>

```css
background: var(--bg-color-libary-hover); /* Light: #f5f5f5, Dark: #6283a2 */
```

</details>

## 项目树悬停字体

<details><summary>📋 模板 - 项目树悬停字体CSS</summary>

```css
color: #40a9ff; /* Light */
color: #e5e5e5; /* Dark */
```

</details>

## 树行规格汇总

| 属性 | 值 |
|------|-----|
| 行最小高度 | 26px |
| 内容区padding | 3px 0 3px 3px |
| 图标尺寸 | 16x16px |
| 展开箭头 | 16x16px |
| 标签padding | 2px |
| 字号 | 12px |
| 复选框宽度 | 13px |
| 复选框padding-left | 8px |
