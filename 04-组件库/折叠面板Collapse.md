# 折叠面板 (Collapse / Accordion)

## 属性区段标题

```css
/* 类名: .attr-main .title / .element-main .title */
background: var(--common-bg-color-panel-header);
box-sizing: border-box;
cursor: pointer;
font-size: 12px;
font-weight: 400;
height: 25px;
line-height: 12px;
overflow: hidden;
padding: 6px;
text-overflow: ellipsis;
white-space: nowrap;
width: 100%;
```

### 展开/折叠箭头

```css
/* 类名: .attr-main .title::before */
border-left: 6px solid transparent;
border-right: 6px solid transparent;
border-top: 6px solid #ccc;
content: "";
display: inline-block;
transition: all .2s;
vertical-align: middle;
```

### 展开状态
```css
transform: rotate(-45deg);
```

### 折叠状态
```css
/* 类名: .title.collapsed::before */
transform: rotate(-90deg);
margin-top: -3px;
```

## 折叠面板组件

```css
/* 类名: .lc-collapse-box_r7km1 */
/* 折叠区域容器 */
```

### 折叠头部
```css
/* 类名: .lc-collapse-header_ABr06 */
background-color: var(--common-bg-color-panel-header);
/* 可点击, 展开/折叠 */

/* data-status="open" — 展开状态 */
/* data-status="closed" — 折叠状态 */
```

### 悬停效果
```css
/* 类名: .hover-bg-color_QrVDF */
/* 悬停背景色 */
```

## 图层组折叠

```css
/* 类名: .group-slider (展开) */
transform: rotate(-45deg);
border-top: 6px solid var(--border-color-layout_toggler);

/* 类名: .group-slider-collapsed (折叠) */
transform: rotate(-90deg);
margin-top: -3px;
```

## 验证提示折叠

```css
/* 类名: .validatebox-tip */
display: none;
height: auto;
position: absolute;
width: 200px;
z-index: 9900000;

/* 内容 */
/* 类名: .validatebox-tip-content */
background: #ffc;
border: 1px solid #c93;
font-size: 12px;
padding: 3px 5px;

/* 箭头指针 */
/* 类名: .validatebox-tip-pointer */
/* 使用 PNG 背景图片 */
```
