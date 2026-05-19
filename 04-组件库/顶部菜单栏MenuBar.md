# 顶部菜单栏 (Menu Bar)

## 容器

<details><summary>📋 模板 - 顶部菜单栏容器CSS</summary>

```css
/* 类名: .top-wrap_e-cph */
display: flex;
background: var(--bg-color-top-bar); /* Light: #58f, Dark: #404040 */
height: 32px;
justify-content: space-between;
position: relative;
user-select: none;
width: 100%;
```

</details>

## 工具栏通用

<details><summary>📋 模板 - 工具栏通用CSS</summary>

```css
/* 类名: .toolbar-common_51-3M */
display: flex;
height: 32px;
flex-grow: 1;
```

</details>

## Logo 区域

<details><summary>📋 模板 - Logo区域CSS</summary>

```css
/* SVG Logo */
border: 0;
height: 33px;
width: 96px;

/* Logo 链接 */
border: 0;
display: block;
height: 33px;
padding: 0 7px;
width: 108px;
```

</details>

## 菜单按钮

<details><summary>📋 模板 - 菜单按钮CSS</summary>

```css
/* 类名: .eda-menu-btn_YzjIq */
height: 22px;
line-height: 30px;
margin-right: 4px;
padding: 0 8px;
border-radius: 2px;
font-size: 14px;
cursor: pointer;

/* 悬停 */
background: var(--bg-color-hover-top-bar); /* Light: #7aa2ff, Dark: #6283a2 */
text-shadow: 1px 0 0 currentColor;

/* 选中/激活 */
background: var(--bg-color-selected-top-bar);
text-shadow: 1px 0 0 currentColor;
```

### 菜单按钮内部结构

```css
/* 顶部文本 */
/* 类名: .eda-menu-btn-top-text_QOuH2 */
font-size: 12px;
border-radius: 2px;

/* 顶部箭头 */
/* 类名: .eda-menu-btn-top-arrow_fZXnz */
border-top-color: #fff;
```

</details>

## 菜单容器

<details><summary>📋 模板 - 菜单容器CSS</summary>

```css
/* 类名: .top-bar-menu-container_IKePh */
display: flex;
flex-grow: 1;

/* 内部菜单 */
/* 类名: .top-bar-menu_JIQpX */
display: flex;
align-items: center;
flex-shrink: 0;
```

</details>

## 版本信息

<details><summary>📋 模板 - 版本信息CSS</summary>

```css
font-size: 14px;
line-height: 32px;
/* 悬停 */
background-color: #d4d4d4;
```

</details>

## 搜索框

<details><summary>📋 模板 - 搜索框CSS</summary>

```css
background: var(--bg-color-top-search); /* Light: #58f */
/* 内部 */
background: hsla(0,0%,100%,.3); /* 半透明白色 */
color: white;
```

</details>

## 用户区域

<details><summary>📖 背景 - 用户区域结构</summary>

```css
/* 右侧区域 */
/* - 通知铃铛 (图标) */
/* - 用户头像 (26x26px, 圆形) */
/* - 状态点 (8x8px) */
```

</details>

## 窗口控制按钮

<details><summary>📋 模板 - 窗口控制按钮CSS</summary>

```css
/* 最小化/最大化/关闭 */
width: 50px;
height: 32px;
background: transparent;
border: none;
color: white;

/* 悬停 */
background: hsla(0,0%,100%,.5);

/* 关闭按钮悬停 */
background: #e81123; /* 红色 */
```

</details>

## 更多溢出菜单

<details><summary>📋 模板 - 更多溢出菜单CSS</summary>

```css
/* 更多菜单按钮 */
.tool-bottom-menu-more {
  width: 32px;
  height: 30px;
  cursor: pointer;
  position: relative;
}

/* 溢出菜单容器 */
min-height: 32px;
padding: 4px 8px;
border: 1px solid var(--border-color-top-bar-menu-more);
box-shadow: 0 1px 6px rgba(0,0,0,.2);
z-index: 1100;
```

</details>

## 顶部栏尺寸汇总

| 元素 | 宽度 | 高度 | 字号 | 备注 |
|------|------|------|------|------|
| 顶部栏整体 | 100% | 32px | — | flex布局 |
| Logo区域 | 108px | 33px | — | SVG 96x33px |
| 菜单按钮 | auto | 22px | 14px | padding: 0 8px |
| 搜索框 | flex-grow | 32px | — | 半透明背景 |
| 版本信息 | auto | 32px | 14px | line-height: 32px |
| 更多菜单按钮 | 32px | 30px | — | 溢出菜单入口 |
| 窗口控制按钮 | 50px | 32px | — | 最小化/最大化/关闭 |
