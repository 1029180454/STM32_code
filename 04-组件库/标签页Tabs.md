# 标签页 (Tabs)

> **强制规则**: 标签选中指示线 `3px solid #1890ff`（水平）或 `2px solid #1890ff`（垂直），选中态 `font-weight: bolder`，字号 `12px`。

## 禁止事项

- ❌ 禁止选中指示线使用非 `#1890ff` 颜色
- ❌ 禁止指示线宽度使用非 `3px`（水平）或 `2px`（垂直）
- ❌ 禁止标签字号使用非 `12px`
- ❌ 禁止使用 Ant Design Tabs 样式
- ❌ 禁止使用下划线作为选中指示（必须用顶部边框线）

## 标签容器

<details><summary>📋 模板 - 标签容器CSS</summary>

```css
/* 类名: .tab-container_usfqJ */
background: var(--bg-color-panel-tabs); /* Light: #f0f0f0, Dark: #404040 */
position: absolute;
z-index: 2;

/* 标签包裹 */
.tabs-container, .tabs-wrap {
  background: #fff;
  overflow: hidden;
  width: 100%;
  position: relative;
}
```

</details>

## 标签头部

<details><summary>📋 模板 - 标签头部CSS</summary>

```css
/* 标准标签头部 */
.tabs-header {
  background: #e0ecff;
  border: 1px solid #8db2e3;
  border-bottom: 0;
  padding: 0;
  position: relative;
}

/* 标签滚动按钮 */
.tabs-scroller-left, .tabs-scroller-right {
  width: 18px;
  height: 28px;       /* 标准 */
  height: 27px;       /* plain变体 */
  border: 1px solid #8db2e3;
  cursor: pointer;
  position: absolute;
  top: -1px;          /* 标准 */
  top: 2px;           /* plain变体 */
  display: none;      /* 默认隐藏 */
}
```

</details>

## 标签项

<details><summary>📋 模板 - 标签项基础CSS</summary>

```css
/* 类名: .tabItem_IKRIi */
display: flex;
align-items: center;
justify-content: center;
cursor: pointer;
user-select: none;
```

</details>

### 面板标签变体

<details><summary>📋 模板 - 面板标签变体CSS</summary>

```css
/* 类名: .tabPanel_mOJir */
font-size: 12px;
border: 1px solid var(--border-color-panel-tab);
padding: 3px 18px;

/* 激活态 */
background: var(--bg-color-selected-panel-tab); /* Light: #fff, Dark: #4e4e4e */
```

</details>

### 标签内部文本

<details><summary>📋 模板 - 标签内部文本CSS</summary>

```css
.tabs-inner {
  color: #333;
  padding: 0 10px;
  text-align: center;
  display: inline-block;
  white-space: nowrap;
  text-decoration: none;
}
```

</details>

### 激活指示线

<details><summary>📋 模板 - 激活指示线CSS</summary>

```css
/* 类名: .show-line_V3tWy::before */
content: "";
position: absolute;
top: 0;
border-top: 3px solid #1890ff;

/* 选中态 */
.tabs-selected {
  background: #fff;
  font-weight: bolder;
  color: #1890ff;
}
```

</details>

### 底部标签

<details><summary>📋 模板 - 底部标签CSS</summary>

```css
border-top: 1px solid var(--border-color-panel-tab);
```

</details>

### 垂直标签 (左/右)

<details><summary>📋 模板 - 垂直标签CSS</summary>

```css
width: 24px;
writing-mode: vertical-rl; /* 或 vertical-lr */
padding: 8px 2px 8px 0;
```

</details>

### 垂直标签头部

<details><summary>📋 模板 - 垂直标签头部CSS</summary>

```css
/* 左侧标签头部 */
.tabs-header-left {
  width: 30px;
  float: left;
  height: 100%;
}

/* 标签列表 */
.tabs-header-left .tabs {
  width: 25px;
  display: flex;
  flex-direction: column;
  height: 100%;
  padding: 0;
}

/* 标签项 */
.tabs-header-left li {
  width: 100%;
  height: auto;
  padding: 0 8px;
  flex-grow: 1;
  margin: 0;
  border: none;
  position: relative;
}

/* 左侧选中态 */
border-right: 2px solid #1890ff;
border: none except right border;
```

</details>

### 带图标标签

<details><summary>📋 模板 - 带图标标签CSS</summary>

```css
.tabs-icon {
  width: 16px;
  height: 16px;
  left: 10px;
  top: 5px;
  position: absolute;
}

.tabs-with-icon {
  padding-left: 18px;
}
```

</details>

### 可关闭标签

<details><summary>📋 模板 - 可关闭标签CSS</summary>

```css
.tabs-closable {
  padding-right: 8px;
}
```

</details>

## 标签固定按钮

<details><summary>📋 模板 - 标签固定按钮CSS</summary>

```css
/* 类名: .tab-pin_o3bJ- */
width: 24px;
height: 24px;
background: var(--bg-color-tabs); /* Light: #ddd, Dark: #353535 */
display: flex;
align-items: center;
justify-content: center;
cursor: pointer;
flex-shrink: 0;
```

</details>

## 标签按钮变体

<details><summary>📋 模板 - 标签按钮变体CSS</summary>

```css
/* 类名: .tabBtn_7dKEc */
/* 激活态 */
background: var(--bg-color-selected-panel-tab);
color: #1890ff;
```

</details>

## 标签卡片变体

<details><summary>📋 模板 - 标签卡片变体CSS</summary>

```css
/* 类名: .tabCard_GmPpZ */
font-size: 12px;
min-width: 72px;
padding: 3px 0;

/* 激活态 */
font-weight: bolder;
```

</details>

## 编辑器标签栏

<details><summary>📋 模板 - 编辑器标签栏CSS</summary>

```css
/* .tabbar-panel */
position: fixed;
/* 带 top/left/width/height 定位 */
```

</details>

## 面板标签页栏对比

| 位置 | 高度 | 标签项宽度 | 标签项高度 | 字号 |
|------|------|-----------|-----------|------|
| 左侧面板 .left-tree-tab | 25px | 70px固定 | 25px | 12px |
| 左侧面板 .tab-area | 27px | auto(flex:1) | 23px | 12px |
| 底部面板 | 同tab-area | auto(flex:1) | 23px | 12px |
| 右侧面板 | 同tab-area | auto(flex:1) | 23px | 12px |
